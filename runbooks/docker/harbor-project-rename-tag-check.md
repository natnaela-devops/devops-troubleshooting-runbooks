# Harbor login succeeds but a build script cannot verify a tag

A WebView build switched registry projects. Login succeeded, then the tag check reported an unknown repository. A run with explicit build parameters worked.

## Investigation

1. Print the intended registry, project, repository, version and platform before making changes. Compare script defaults and arguments with the actual Harbor project and the image reference expected by deployment.

2. Test repository visibility with the same identity used by the script. Check project membership and read/push scope. An absent repository, an absent tag, and insufficient permission need separate handling.

3. For a first publication, use the approved project creation and push workflow. Only treat a confirmed absent tag as available after the target project and permissions have been verified. Fail closed on auth errors, transport failures or an existing release tag.

## Verification

After publication, resolve the full reference using the deployment identity and compare the advertised digest with the build output. An explicit-parameter build succeeded in the incident. A permanent change to the script defaults requires a separate test.
