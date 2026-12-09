<!-- markdownlint-disable -->

# Hardening Report: chuhlomin--render-template--binary/v1.12

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **chuhlomin--render-template--binary/v1.12** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub expressions are inserted straight into the 'Download binary' run script: `OS=$(echo "${{ runner.os }}" | tr '[:upper:]' '[:lower:]')` and `ARCH=$(echo "${{ runner.arch }}" | tr '[:upper:]' '[:lower:]')`. Use the $RUNNER_OS and $RUNNER_ARCH env vars, in double quotes, instead.

Locations:

- `action.yml:46`
- `action.yml:48`

### script-injection (severity: high)

Rule (a): the 'Run' step's run script is entirely a GitHub expression: `run: "${{ env.RENDER_TEMPLATE_BIN }}"`. The env.* value is substituted into the script before the shell runs it, and it comes from $GITHUB_ENV, which the calling workflow or earlier steps can change. Use `"$RENDER_TEMPLATE_BIN"` instead.

Locations:

- `action.yml:89`

### github-env-injection (severity: high)

`echo "RENDER_TEMPLATE_BIN=$DEST/$BINARY" >> "$GITHUB_ENV"` writes a value built from the inherited $RUNNER_TEMP (DEST) and from runner.os/runner.arch expressions (BINARY). No `printf '%s' ... | tr -d '\n\r'` step runs first to strip newlines.

Locations:

- `action.yml:78`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/binary/action.yml b/binary/action.yml
index 5c7ae7a..d2e9e7b 100644
--- a/binary/action.yml
+++ b/binary/action.yml
@@ -36,16 +36,33 @@ outputs:
 runs:
   using: composite
   steps:
     - name: Download binary
       shell: bash
       env:
         GH_TOKEN: ${{ github.token }}
-        ACTION_REPO: ${{ github.action_repository }}
-        ACTION_REF: ${{ github.action_ref }}
+        ACTION_REPO: 'chuhlomin/render-template'
+        ACTION_REF: 'v1.12'
       run: |
-        OS=$(echo "${{ runner.os }}" | tr '[:upper:]' '[:lower:]')
+        OS=$(echo "$RUNNER_OS" | tr '[:upper:]' '[:lower:]')
         [ "$OS" = "macos" ] && OS="darwin"
-        ARCH=$(echo "${{ runner.arch }}" | tr '[:upper:]' '[:lower:]')
+        ARCH=$(echo "$RUNNER_ARCH" | tr '[:upper:]' '[:lower:]')
         [ "$ARCH" = "x64" ] && ARCH="amd64"
         [ "$ARCH" = "arm" ] && ARCH="armv7"
         EXT=""
@@ -75,7 +92,8 @@ runs:
           fi
         fi
         [ "$OS" != "windows" ] && chmod +x "$DEST/$BINARY"
-        echo "RENDER_TEMPLATE_BIN=$DEST/$BINARY" >> "$GITHUB_ENV"
+        safe_bin=$(printf '%s' "$DEST/$BINARY" | tr -d '\n\r')
+        echo "RENDER_TEMPLATE_BIN=$safe_bin" >> "$GITHUB_ENV"
 
     - name: Run
       id: run
@@ -86,4 +104,4 @@ runs:
         INPUT_VARS_PATH: ${{ inputs.vars_path }}
         INPUT_RESULT_PATH: ${{ inputs.result_path }}
         INPUT_TIMEZONE: ${{ inputs.timezone }}
-      run: "${{ env.RENDER_TEMPLATE_BIN }}"
+      run: '"$RENDER_TEMPLATE_BIN"'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

I fixed every finding in action.yml and re-applied the previous harden's changes. I haven't run the action to test these changes.

- **Script injection in 'Download binary':** the script no longer has `${{ runner.os }}` and `${{ runner.arch }}` written into it. It reads them from "$RUNNER_OS" and "$RUNNER_ARCH" instead.
- **Script injection in 'Run':** this step now runs '"$RENDER_TEMPLATE_BIN"' instead of putting `${{ env.RENDER_TEMPLATE_BIN }}` into the script.
- **GITHUB_ENV injection:** newlines are now stripped from the binary path with `printf '%s' ... | tr -d '\n\r'` before it is written to $GITHUB_ENV.
- **Re-applied prior fix:** the release download now uses upstream's repository and release tag (ACTION_REPO='chuhlomin/render-template', ACTION_REF='v1.12'). Before, it used the mirror's own repository and ref, which have no releases.

