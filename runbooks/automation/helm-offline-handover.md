# Verify that a deployed Helm release can be reproduced offline

The handover recorded deployed values for 29 Helm releases and verified offline chart packages for 18. A release with exported values still needs a matching chart and available image artifacts.

## Investigation

1. Start from `helm list -A` and record namespace, release revision, chart name/version and application version. Save user-supplied values in a restricted location. Review computed values separately because they include chart defaults. Either output can contain credentials.

2. For each offline chart, inspect `helm show chart "$PACKAGE"`, record its checksum and check bundled dependencies. Render it against the saved user values in an isolated workspace. Protect rendered manifests as they can contain Secrets.

3. Compare relevant rendered resources to the deployed release. Account for cluster capabilities, admission changes, external secrets and environment-provided objects. Verify workload image references against artifacts available on eligible workers.

## Verification

Track values captured, chart matched, images available and isolated install tested as separate columns. List gaps explicitly. The package count in this case did not establish 29 successful offline reinstalls.
