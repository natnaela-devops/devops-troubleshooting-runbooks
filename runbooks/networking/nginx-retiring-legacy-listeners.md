# Retire an obsolete NGINX listener without taking down a shared route

The DMZ work covered an old ingress listener, superseded virtual hosts and a USSD stream whose traffic had moved to a separately exposed service. A listener can still accept connections after its original backend is retired.

## Diagnose and correct

1. Record the current socket owner, effective server/stream blocks and include paths. Identify wildcard binds, SNI maps, default servers, shared upstreams and the current public route for each consumer. Review traffic over a representative interval with the service owner.

2. For each candidate, determine the replacement endpoint. Test the replacement from the actual client network and capture a meaningful application result. A successful WebView probe says nothing about a USSD integration.

3. Save the enabled links and referenced files in a protected location. Retire only the named listener or site after checking which other routes reference its maps, log definitions or upstreams. Syntax-test the resulting complete configuration before reloading.

## Acceptance and rollback

Verify the retired socket or host behavior as intended and repeat the retained routes' pre-change checks on the VIP. Removing a virtual host on shared 443 need not close the socket. Restore the previous include and reload if another route changes behavior.
