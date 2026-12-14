<!-- markdownlint-disable -->

# Hardening Report: ai-action--ollama-action/v2.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ai-action--ollama-action/v2.0.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml uses tag refs instead of full commit SHAs: 'uses: ai-action/setup-ollama@v2' (line 30), 'uses: ai-action/setup-ollama@v2' (line 34), 'uses: actions/cache@v6' (line 40).

Locations:

- `action.yml:30`
- `action.yml:34`
- `action.yml:40`

### script-injection (severity: high)

Rule (b) is violated: the 'Run model' step expands workflow-controlled env vars without quotes. In 'ollama run $MODEL "$(printf '%q' $PROMPT)"', MODEL (from inputs.model) and PROMPT (from inputs.prompt) are both unquoted, so word splitting and glob expansion apply to their values. Fix: ollama run "$MODEL" "$PROMPT".

Locations:

- `action.yml:52`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 59cb577..35529c2 100644
--- a/action.yml
+++ b/action.yml
@@ -49,9 +49,9 @@ runs:
         EOF=EOF_OLLAMA_$(openssl rand -hex 12)
         {
           echo "response<<$EOF"
-          ollama run $MODEL "$(printf '%q' $PROMPT)"
-          echo $EOF
-        } >> $GITHUB_OUTPUT
+          ollama run "$MODEL" "$PROMPT"
+          echo "$EOF"
+        } >> "$GITHUB_OUTPUT"
       env:
         MODEL: ${{ inputs.model }}
         PROMPT: ${{ inputs.prompt }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned both ai-action/setup-ollama@v2 references to 1dba75d3eaeff2001aa51bbb2b88ef1154499b7e and actions/cache@v6 to 55cc8345863c7cc4c66a329aec7e433d2d1c52a9, keeping the tag as a trailing comment. Put the same fix back on the 'Run model' step that the previous harden used: the command is now ollama run "$MODEL" "$PROMPT", and "$EOF" and "$GITHUB_OUTPUT" are quoted. That step already used a random heredoc delimiter, so nothing changed there. Behaviour change: upstream's unquoted printf '%q' $PROMPT split the prompt into words and joined them with no spaces between, so a multi-word prompt reached the model mangled. With the quotes, the prompt now reaches ollama exactly as written. Nothing was run to test it.

