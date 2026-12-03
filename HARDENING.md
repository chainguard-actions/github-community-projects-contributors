<!-- markdownlint-disable -->

# Hardening Report: github-community-projects--contributors/v2.0.19

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **github-community-projects--contributors/v2.0.19** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The docker action's runs.image points to a mutable tag rather than an immutable SHA256 digest: `image: "docker://ghcr.io/github-community-projects/contributors:v2"`. Whoever can push that tag can change the code this action runs. Pin it to a digest, e.g. `docker://ghcr.io/github-community-projects/contributors@sha256:<digest> # v2`.

Locations:

- `action.yml:7`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8c67b8c..fefec67 100644
--- a/action.yml
+++ b/action.yml
@@ -4,7 +4,7 @@ author: "github"
 description: "A GitHub Action to report out contributors and contributions to a repository or organization"
 runs:
   using: "docker"
-  image: "docker://ghcr.io/github-community-projects/contributors:v2"
+  image: "docker://ghcr.io/github-community-projects/contributors:v2@sha256:c8f72951fa069eab2ac73b21ed114a3fde961076245fbf4bac16d651b6a10325"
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

Pinned runs.image to docker://ghcr.io/github-community-projects/contributors:v2@sha256:c8f72951fa069eab2ac73b21ed114a3fde961076245fbf4bac16d651b6a10325. That is the digest of the v2.0.19 image, which matches this version. The floating v2 tag now resolves to a newer digest (5537845e...), so the version-specific digest was used. The docker:// scheme and the v2 tag are kept inline. This is the same change as the previous harden.

