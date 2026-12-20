# Trace a failing HTTPS route through a DMZ proxy and Traefik

WebView and monitoring routes were checked while ingress was consolidated onto HTTPS. Internal worker responses and external browser access were tested separately.

## Investigation

1. Map one request from the client hostname through the VIP, proxy upstream, Traefik entrypoint, route, Service and ready EndpointSlices. Write down the expected status, content type and recognizable response for that path.

2. Test DNS and then the same HTTPS name against the intended VIP with `curl --resolve "$HOST:443:$VIP" -sS -o /dev/null -w '%{http_code}\n' "https://$HOST/$TEST_PATH"`. Keep certificate verification active. A test by bare IP changes hostname and SNI behavior.

3. Compare the load balancer’s request with the matching worker entrypoint using the original Host header and correct upstream protocol. Check per-worker responses, route matchers, TLS settings and endpoint readiness. A 401 from an API and 200 HTML from a fallback are different results.

4. During consolidation keep the existing working route available until a client on the intended network verifies the new route. Test each hostname and service individually before retiring a legacy listener.

## Verification

Verify the user-facing page or read-only API response through the VIP. Record hostname, path, network vantage point and expected backend. An internal 200 alone does not establish external route acceptance.
