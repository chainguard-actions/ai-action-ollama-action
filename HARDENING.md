<!-- markdownlint-disable -->

# Hardening Report: ai-action--ollama-action/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ai-action--ollama-action/v2.0.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml references actions by mutable tags instead of 40-char commit SHAs: 'uses: ai-action/setup-ollama@v2' (line 30), 'uses: ai-action/setup-ollama@v2' (line 34), 'uses: actions/cache@v5' (line 40).

Locations:

- `action.yml:30`
- `action.yml:34`
- `action.yml:40`

### script-injection (severity: high)

Rule (b): in the 'Run model' step, env vars that come from workflow inputs are expanded without quotes: 'ollama run $MODEL "$(printf '%q' $PROMPT)"'. $MODEL (inputs.model) and $PROMPT (inputs.prompt) are both unquoted, so the shell splits them on whitespace and expands glob characters in them. Fix: use "$MODEL" and "$PROMPT". The heredoc delimiter is built with openssl rand, so the $GITHUB_OUTPUT write itself passes the github-env-injection check.

Locations:

- `action.yml:52`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In the 'Run model' step, the output of `ollama run $MODEL "$(printf '%q' $PROMPT)"` — which is derived from `inputs.model` and `inputs.prompt` (untrusted inputs) — is written directly to `$GITHUB_OUTPUT` using a multiline heredoc pattern without the required sanitization step (`printf '%s' ... | tr -d '\n\r'`). An attacker-controlled newline character in either input can inject arbitrary key=value pairs into `$GITHUB_OUTPUT`, poisoning downstream steps that consume the `response` output.

Locations:

- `action.yml:48`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index e27e965..9e70cee 100644
--- a/action.yml
+++ b/action.yml
@@ -49,7 +49,7 @@ runs:
         EOF=EOF_OLLAMA_$(openssl rand -hex 12)
         {
           echo "response<<$EOF"
-          ollama run $MODEL "$(printf '%q' $PROMPT)"
+          ollama run "$MODEL" "$(printf '%q' "$PROMPT")"
           echo $EOF
         } >> $GITHUB_OUTPUT
       env:

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, prior-fix

**Notes:**

All four findings are fixed in action.yml.

- **Pinned actions:** `ai-action/setup-ollama@v2` (used twice) is now pinned to commit 1dba75d3eaeff2001aa51bbb2b88ef1154499b7e, and `actions/cache@v5` to caa296126883cff596d87d8935842f9db880ef25. Each keeps a `# v2` / `# v5` comment so the tag is still readable.
- **Quoting (also re-applies the previous harden's patch):** the 'Run model' step now runs `ollama run "$MODEL" "$(printf '%q' "$PROMPT")"`. `$EOF` and `$GITHUB_OUTPUT` are quoted too.
- **Output write:** the multi-line response is still written between heredoc markers to `$GITHUB_OUTPUT`. The end marker is regenerated on every run with `openssl rand -hex 12`, so a value can't guess it to close the block early. I deliberately did not strip newlines from the response: that would merge a multi-line response into one line.

One behaviour change: upstream passed `$PROMPT` unquoted to `printf '%q'`, which printed the prompt's words joined with no spaces. Quoting it passes the prompt as one argument with its spaces kept, the same as the previous harden. Nothing was run or tested here.

