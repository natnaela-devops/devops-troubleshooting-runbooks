# DMZ VIP disappears while NGINX still serves locally

The DMZ recovery procedure traced VIP loss to a Keepalived tracking script that checked a retired identity proxy. NGINX could serve the application on its host address while the service address was absent.

## Diagnose and correct

1. Compare the same HTTPS request via the host address and VIP. Use the application hostname in both requests, for example `curl --resolve "$HOST:443:$IP" -sS -o /dev/null -w '%{http_code}\n' "https://$HOST/$PATH_TO_CHECK"`. Record whether failure occurs before TLS or in the application.

2. Inspect `ip -br addr`, `systemctl is-active nginx keepalived`, and recent Keepalived state transitions. Check each eligible peer for VIP ownership before intervening. A single retained host can demonstrate address recovery but cannot demonstrate peer failover.

3. Locate the active `track_script` and its `vrrp_script`. Inspect the target, execution identity, timeout, rise/fall thresholds and weight. Run the actual probe locally under its configured identity. In this case the retired dependency could fail while the intended routes were healthy.

4. The recovery procedure introduced a loopback-only NGINX health endpoint and tested its body and binding before replacing the tracked check. Back up the original script, owner and mode. Run `nginx -t` before a reload. Let Keepalived reevaluate the check.

## Acceptance and rollback

Watch ownership across several check intervals and retest both application routes through the VIP from the client network. Record separately whether a peer takeover was exercised. If the new probe is incorrect, restore the previous managed configuration and follow the established VIP recovery procedure. Do not assign the VIP manually while ownership is uncertain.
