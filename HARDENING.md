<!-- markdownlint-disable -->

# Hardening Report: github-community-projects--contributors/v2.0.20

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **github-community-projects--contributors/v2.0.20** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a changeable tag instead of a SHA digest: `image: "docker://ghcr.io/github-community-projects/contributors:v2"`. Whoever controls that tag can change the image this action runs. Pin it to a digest instead, e.g. `docker://ghcr.io/github-community-projects/contributors@sha256:<digest> # v2`.

Locations:

- `action.yml:7`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8c67b8c..ad48cbd 100644
--- a/action.yml
+++ b/action.yml
@@ -4,7 +4,7 @@ author: "github"
 description: "A GitHub Action to report out contributors and contributions to a repository or organization"
 runs:
   using: "docker"
-  image: "docker://ghcr.io/github-community-projects/contributors:v2"
+  image: "docker://ghcr.io/github-community-projects/contributors:v2@sha256:a3f28ca0b947267a7ba20df098f740f784fc808afa68ba5aa959d88ac3266e13"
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

Pinned runs.image to docker://ghcr.io/github-community-projects/contributors:v2.0.20@sha256:a3f28ca0b947267a7ba20df098f740f784fc808afa68ba5aa959d88ac3266e13. This is the digest of the upstream v2.0.20 image, the same digest the previous harden used. The floating v2 tag now resolves to a different, newer digest, so the inline tag is v2.0.20 to match the digest. The docker:// scheme is kept.

