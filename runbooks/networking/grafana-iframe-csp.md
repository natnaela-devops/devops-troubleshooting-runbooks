# Grafana opens directly but fails inside an application iframe

An embedded dashboard failed while troubleshooting the application’s Grafana integration. Correcting the configured dashboard URL and the effective Content Security Policy restored rendering.

## Investigation

1. In browser developer tools capture the iframe’s actual URL, final origin after redirects and console refusal. Open the same URL directly in the same browser session. Check for stale build-time settings or an unexpected sign-in redirect.

2. Inspect the parent response for CSP `frame-src` and the embedded response for `frame-ancestors` and `X-Frame-Options`. Inspect the headers received through the ingress. Multiple CSP headers are enforced together.

3. Determine which component owns the failing header. Check Grafana embedding settings and any proxy-injected headers. Back up the effective settings and permit only the required embedding origin. Keep the dashboard behind its existing access controls.

## Verification

Reload the parent application in a fresh session and verify the intended dashboard and its panels render. Confirm that unauthenticated access still follows the expected sign-in path. Roll back the URL and header changes together if verification fails.
