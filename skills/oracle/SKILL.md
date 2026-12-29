---
name: oracle
description: >-
  Cross-validate hard bugs, architecture decisions, or refactors by packing
  minimal relevant files with code2prompt and querying a separate model through
  the local agentgateway. Use when stuck in a loop, verifying high-risk
  changes, or needing an independent second opinion.
metadata:
  version: "0.4.0"
---

# Oracle — Second-Model Review

Bundle a cold-start brief and minimal source files with `code2prompt`, then
send a single-shot request through the local `agentgateway` to a different
model for independent review. Treat all oracle output as advisory; verify
against compiler output and tests before applying changes.

## Execution Workflow

1. **Select minimal files.** Pick only the files needed to reproduce or reason
   about the issue. Never dump the entire repository.
2. **Pack context with `code2prompt`.** Check token count (`--tokens`),
   exclude noise, and write to `/tmp/oracle_ctx.md`:
   ```bash
   code2prompt src/target_module --include "*.rs" --exclude "*test*" --tokens --output-file /tmp/oracle_ctx.md
   ```
   Use `--diff` instead of broad directories when reviewing uncommitted changes.
3. **Write the cold-start prompt (`/tmp/oracle_prompt.md`).** The target model
   has zero prior context—include everything needed to answer cold:
   - **Context:** Stack, crate/module layout, and key invariants.
   - **Problem:** Exact compiler error, failing test, or architectural question, plus what was already tried.
   - **Constraints:** Public API compatibility, zero-copy/perf budgets, or forbidden changes.
   - **Output:** Request a concrete patch plan, failure modes, or ranked tradeoffs.
4. **Query a different model via `agentgateway`.** Choose a model alias routed
   by your gateway that differs from the active session model:
   ```bash
   jq -n --rawfile prompt /tmp/oracle_prompt.md --rawfile ctx /tmp/oracle_ctx.md \
     '{
       model: "oracle-model",
       messages: [
         {role: "system", content: "You are an independent senior engineer performing a cold code and architecture review. Be direct, surface hidden edge cases, and skip filler."},
         {role: "user", content: (\(prompt + "\n\n" + \)ctx)}
       ]
     }' | curl -sS http://localhost:3000/v1/chat/completions \
       -H "Content-Type: application/json" \
       -d @- | jq -r '.choices[0].message.content' > /tmp/oracle_reply.md
   ```
   *(Adjust `http://localhost:3000` and `"oracle-model"` to match your gateway listener port and configured model route.)*
5. **Verify and clean up.** Read `/tmp/oracle_reply.md`, verify every claim
   against the codebase and test suite, then delete `/tmp/oracle_*`.

## Guardrails

- **Model diversity:** Always pick a different model family/route than the one running the current Antigravity session.
- **No secrets:** Never include `.env`, credentials, or keys in `--include` globs.
- **Token ceiling:** Keep bundles under ~30k tokens; narrow globs if larger.
- **No blind edits:** Never apply oracle suggestions without running local builds and tests.
