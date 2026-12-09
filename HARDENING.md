<!-- markdownlint-disable -->

# Hardening Report: chuhlomin--render-template/v1.13

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **chuhlomin--render-template/v1.13** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/chuhlomin/render-template:v1.13"`. Pin it to the digest instead, e.g. ghcr.io/chuhlomin/render-template@sha256:<digest> # v1.13.

Locations:

- `action.yml:37`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1934780..9eceb82 100644
--- a/action.yml
+++ b/action.yml
@@ -34,4 +34,4 @@ outputs:
 
 runs:
   using: docker
-  image: "docker://ghcr.io/chuhlomin/render-template:v1.13"
+  image: "docker://ghcr.io/chuhlomin/render-template:v1.13@sha256:41e619a40f9db32747557eb8d3bc04f95c49d72dd7abb821b4ca880ffb3238b7"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to its digest: docker://ghcr.io/chuhlomin/render-template:v1.13@sha256:41e619a40f9db32747557eb8d3bc04f95c49d72dd7abb821b4ca880ffb3238b7. I kept the docker:// scheme and the v1.13 tag. The digest came from a registry lookup and matches the one the previous harden used.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

In binary/action.yml, the "Download binary" step took ACTION_REPO and ACTION_REF from github.action_repository and github.action_ref. On the mirror those name the mirror repository and one of its commits, and the mirror has no releases with upstream's assets. Both are now quoted literals: 'chuhlomin/render-template' (from action_name) and 'v1.13' (upstream_version). Everything else in the script is unchanged, including the fallback for an unset repository and the code that maps a commit to a release tag. That code no longer runs for 'v1.13', since it only applies to a 40-character commit SHA. I haven't run the action to confirm the download now works.

