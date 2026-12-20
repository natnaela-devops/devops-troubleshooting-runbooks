# SeaweedFS upload succeeds but the browser cannot render the image

An advertisement service used an internal S3-compatible endpoint while browser clients needed an HTTPS object URL. The investigation also uncovered a NetworkPolicy gap on the S3 gateway-to-filer path.

## Investigation

1. Inspect the actual image URL in browser developer tools. Record scheme, hostname, object path and response code. A cluster DNS name can be valid for the uploader while unreachable from the browser.

2. Using a known nonsensitive test object, compare the response from the S3 endpoint inside the cluster with the public object route. Inspect host and path matching, TLS, content type and response body type. An HTML fallback can return 200 for a missing image.

3. If internal object lookup also fails, correlate the S3 gateway logs with filer readiness and Service endpoints. Check both egress from the gateway and ingress to the filer against the deployed service ports and pod selectors.

4. Keep the SDK endpoint internal where appropriate and configure browser-facing object URLs separately. Limit ingress exposure to the intended asset prefix and scope the gateway-to-filer policy to the required peers.

## Verification

Upload a test image via the application, fetch that exact object from the browser network and verify it renders in the UI. Check the intended access policy on an unrelated prefix.
