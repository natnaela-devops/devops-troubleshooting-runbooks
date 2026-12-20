# NGINX stream forwarding to a loopback TLS listener

The DMZ had two documented layouts: direct HTTPS listeners and a compatibility site with a stream front end and a loopback TLS listener expecting PROXY protocol. The active include chain determines which troubleshooting path applies.

## Diagnose and correct

1. Inspect `sudo nginx -t`, `sudo ss -lntp` and the locally reviewed output of `sudo nginx -T`. Trace the enabled site symlink, public listener, stream map, upstream, loopback listener and final HTTP proxy. Keep full config dumps private.

2. On the compatibility path, check that the outer stream proxy and inner listener agree about PROXY protocol. TLS preread inspects the handshake to select an upstream. TLS termination occurs on the listener configured for SSL. A direct HTTPS probe to a listener expecting a PROXY header is an invalid test.

3. Probe the public listener with the real SNI/Host using `curl --resolve`. Test each supported hostname and dedicated port. Where a legacy plaintext path is deliberately retained, test it separately with a nonsensitive request. Use the configured worker-side protocol when checking the upstream.

4. Preserve the original site file and record which configuration links were enabled. Activate the intended layout through the managed include path. Check for duplicate binds, unknown stream directives and loopback address collisions before reload.

## Acceptance and rollback

After reload, repeat the same probes and compare application responses with the baseline. Inspect current logs for malformed PROXY headers or TLS errors. If validation fails, restore the former includes, validate syntax and reload. [NGINX SSL preread documentation](https://nginx.org/en/docs/stream/ngx_stream_ssl_preread_module.html)
