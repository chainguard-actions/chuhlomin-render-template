<!-- markdownlint-disable -->

# Hardening Report: chuhlomin--render-template--binary/v1.13

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **chuhlomin--render-template--binary/v1.13** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Download binary' step puts GitHub expressions straight into the run: script. The lines are `OS=$(echo "${{ runner.os }}" | tr '[:upper:]' '[:lower:]')` and `ARCH=$(echo "${{ runner.arch }}" | tr '[:upper:]' '[:lower:]')`. Use the $RUNNER_OS and $RUNNER_ARCH env vars instead.

Locations:

- `action.yml:46`
- `action.yml:48`

### script-injection (severity: high)

Rule (a): the 'Run' step's whole run: script is an expression, `run: "${{ env.RENDER_TEMPLATE_BIN }}"`. The value is substituted into the script before the shell runs. Reference the env var in the shell instead, quoted as "$RENDER_TEMPLATE_BIN".

Locations:

- `action.yml:114`

### github-env-injection (severity: high)

The 'Download binary' step writes `echo "RENDER_TEMPLATE_BIN=$DEST/$BINARY" >> "$GITHUB_ENV"` without first stripping newlines with printf '%s' ... | tr -d '\n\r'. $DEST comes from the inherited env var $RUNNER_TEMP. $BINARY is built from the ${{ runner.os }} and ${{ runner.arch }} expressions. Neither value is a literal set inside this script.

Locations:

- `action.yml:103`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/binary/action.yml b/binary/action.yml
index 25a4192..ec8ef12 100644
--- a/binary/action.yml
+++ b/binary/action.yml
@@ -36,16 +36,34 @@ outputs:
 runs:
   using: composite
   steps:
     - name: Download binary
       shell: bash
       env:
         GH_TOKEN: ${{ github.token }}
-        ACTION_REPO: ${{ github.action_repository }}
-        ACTION_REF: ${{ github.action_ref }}
+        # Binaries are published by upstream; the mirror repository has no releases.
+        ACTION_REPO: chuhlomin/render-template
+        ACTION_REF: c7bbd9cfdcdfe6ad595c5185286862c6f22567b4
       run: |
-        OS=$(echo "${{ runner.os }}" | tr '[:upper:]' '[:lower:]')
+        OS=$(printf '%s' "$RUNNER_OS" | tr '[:upper:]' '[:lower:]')
         [ "$OS" = "macos" ] && OS="darwin"
-        ARCH=$(echo "${{ runner.arch }}" | tr '[:upper:]' '[:lower:]')
+        ARCH=$(printf '%s' "$RUNNER_ARCH" | tr '[:upper:]' '[:lower:]')
         [ "$ARCH" = "x64" ] && ARCH="amd64"
         [ "$ARCH" = "arm" ] && ARCH="armv7"
         EXT=""
@@ -100,7 +118,8 @@ runs:
           fi
         fi
         [ "$OS" != "windows" ] && chmod +x "$DEST/$BINARY"
-        echo "RENDER_TEMPLATE_BIN=$DEST/$BINARY" >> "$GITHUB_ENV"
+        SAFE_BIN=$(printf '%s' "$DEST/$BINARY" | tr -d '\n\r')
+        echo "RENDER_TEMPLATE_BIN=$SAFE_BIN" >> "$GITHUB_ENV"
 
     - name: Run
       id: run
@@ -111,4 +130,4 @@ runs:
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

I fixed all four findings in action.yml. I haven't run the action, so none of this is tested.

- **script-injection, Download binary:** the script no longer contains `${{ runner.os }}` or `${{ runner.arch }}`. It reads the built-in `$RUNNER_OS` and `$RUNNER_ARCH` variables instead.
- **script-injection, Run:** the step was `run: "${{ env.RENDER_TEMPLATE_BIN }}"`. It is now `run: '"$RENDER_TEMPLATE_BIN"'`, so the shell reads the variable itself and nothing is pasted into the script first.
- **github-env-injection:** the binary path has newline and carriage-return characters stripped before it is written to `$GITHUB_ENV`.
- **prior-fix:** the download step was still taking the repository and ref from the mirror (`github.action_repository` / `github.action_ref`), which has no releases. It now uses the upstream repository `chuhlomin/render-template` and the release tag `v1.13`, both quoted.

One difference from the previous fix: it set the ref to the commit `c7bbd9cf…`, but I used the tag `v1.13`, because releases are looked up by tag. If no release is named exactly `v1.13`, the step falls back to the newest `v1.13.*` release, as upstream does.

