<!-- markdownlint-disable -->

# Hardening Report: github-community-projects--contributors/v2.0.21

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **github-community-projects--contributors/v2.0.21** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action, and its runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/github-community-projects/contributors:v2"`. Whoever controls that tag can point it at a different image. Pin it to a digest, e.g. `docker://ghcr.io/github-community-projects/contributors@sha256:<digest> # v2`.

Locations:

- `action.yml:7`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8c67b8c..b306587 100644
--- a/action.yml
+++ b/action.yml
@@ -4,7 +4,7 @@ author: "github"
 description: "A GitHub Action to report out contributors and contributions to a repository or organization"
 runs:
   using: "docker"
-  image: "docker://ghcr.io/github-community-projects/contributors:v2"
+  image: "docker://ghcr.io/github-community-projects/contributors:v2@sha256:5537845e70b673b9a20eb14dcc7748e85e08d489052cb08e221027aaa1373f1a"
 branding:
   icon: "users"
   color: "green"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/github-community-projects/contributors:v2@sha256:5537845e70b673b9a20eb14dcc7748e85e08d489052cb08e221027aaa1373f1a. The docker:// scheme and the v2 tag are unchanged. I looked up the digest for both v2 and v2.0.21 and got the same one, so the pin points at the upstream v2.0.21 image. This is the same change the previous harden made. Nothing was run to test it.

