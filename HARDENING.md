<!-- markdownlint-disable -->

# Hardening Report: chuhlomin--render-template/v1.12

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **chuhlomin--render-template/v1.12** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/chuhlomin/render-template:v1.12"`. Pin it to a digest, for example `docker://ghcr.io/chuhlomin/render-template@sha256:<digest> # v1.12`.

Locations:

- `action.yml:37`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index e910f6a..ad0d587 100644
--- a/action.yml
+++ b/action.yml
@@ -34,4 +34,4 @@ outputs:
 
 runs:
   using: docker
-  image: "docker://ghcr.io/chuhlomin/render-template:v1.12"
+  image: "docker://ghcr.io/chuhlomin/render-template:v1.12@sha256:d3f85db65367419fd68511afeb78204c9394684a2b85353eed5d5a908774469c"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/chuhlomin/render-template:v1.12@sha256:d3f85db65367419fd68511afeb78204c9394684a2b85353eed5d5a908774469c. I got the digest with lookup_container_digest, and it is the same digest the previous harden used. The docker:// scheme and the v1.12 tag are kept in the line.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

binary/action.yml: the 'Download binary' step had ACTION_REPO and ACTION_REF set from github.action_repository and github.action_ref. On the mirror those name the mirror repository, which has no releases with upstream's binaries, so the download failed. They are now set to the quoted literals 'chuhlomin/render-template' (from action_name) and 'v1.12' (upstream_version). The rest of the step is unchanged, including the fallback to the default repository and the lookup for the newest matching release when the tag isn't a release. Nothing has been run to test this.

