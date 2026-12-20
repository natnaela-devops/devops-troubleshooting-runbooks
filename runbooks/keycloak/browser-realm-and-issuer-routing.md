# A realm change breaks browser login behind Traefik

A back-office realm change raised the question of whether Traefik selected the realm. Login was subsequently confirmed working. The operator did not attribute the issue to a Traefik defect.

## Diagnose and correct

1. Start at the browser’s authorization redirect. Record the scheme, hostname, realm segment, client ID and redirect origin. Omit tokens, codes, session IDs and personal identifiers. Compare with the frontend’s deployed runtime configuration or compiled build variables.

2. Inspect the matching IngressRoute and active middlewares for redirects, prefix replacement or path stripping. A host-only route can forward the realm path unchanged. Look for explicit evidence before changing ingress.

3. Fetch the relevant realm’s public discovery document from the browser network and the gateway context. Compare the advertised issuer with the gateway’s expected issuer, character for character. Internal service connectivity and the canonical issuer are independent configuration checks.

4. Use a fresh test session and a designated account. Distinguish failure to reach discovery, an identity-provider login error, and a gateway rejecting an already issued token. Inspect only redacted events for the same request window.

## Acceptance and rollback

Verify fresh browser login, return to the intended UI and one protected read through the gateway. A successful landing page alone does not exercise token validation. If reverting a realm change, restore the prior client and issuer settings as a coordinated change.
