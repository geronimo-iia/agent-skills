---
name: spec-review
description: >-
  Review a design document or implementation spec for correctness, consistency,
  and completeness. Applies systematic checks: invariant verification against
  source, data flow tracing, interface cross-validation, concurrency assumption
  audit, scope gap detection, mathematical claim verification, and cross-document
  consistency. Use before handing a spec to an implementer or before executing
  a plan.
metadata:
  version: "0.6.0"
---

# Spec Review

Apply before executing a plan, handing a spec to an implementer, or merging a
design document. A spec is a set of claims — these checks treat them as
falsifiable.

## The checks

### 1. Verify stated invariants against source

Every design has explicit contracts: "X never does Y", "Z is the only site that
mutates W". Treat each as a falsifiable claim. Find the relevant source and
confirm it holds.

- Locate the code that enforces the invariant
- Check that no other code path violates it
- Silent violations (wrong behavior, no error) are more dangerous than loud ones

Example: "ring buffer only fed from `rho_step_head`" — go to source, find every
push site, confirm no other path feeds it.

### 2. Trace data end-to-end

Pick one piece of data — a message, a value, a gradient — and follow it from
origin to consumption. Every handoff is a potential drop, type mismatch, or
ownership problem.

- Origin: where is it created?
- Channel: how does it travel (channel, queue, shared state)?
- Consumer: who reads it, when, under what condition?
- What happens if the channel is full, the consumer is paused, or the producer
  is faster than the consumer?

### 3. Check every interface against both sides

Read the caller and the callee separately, then check they agree on:

- Types — especially return types (`Vec<f32>` vs `Vec<Injunction>` is a real
  class of error)
- Ownership and lifetime — who drops, who borrows
- Timing — blocking vs non-blocking, sync vs async
- Error handling — what happens on failure at each side

If the spec defines an interface, find every call site and every implementation
site and verify they match.

Also check **signature feasibility**: can the function fulfill its stated
contract given only its declared inputs? A signature can be internally
consistent yet unable to do what the spec says — a function computing
"last 10% of data" with no access to data length is this failure mode.
No cross-document lookup needed; the signature alone is the evidence.

Before reporting two things as a contradiction, confirm they are actually
the same thing. **False unification** — treating two distinct functions as
duplicates because they share a name fragment or similar structure — produces
finding that the spec is inconsistent when the spec is correct and the prose
description is wrong. Check mutation profile, return type, and caller intent
before concluding two interfaces conflict. If they differ on any of these,
they are separate functions and the question is whether each is correctly
specified, not whether they should be merged.

### 4. Audit concurrency assumptions

Concurrent code has implicit assumptions about ordering, visibility, and
atomicity. For every concurrent contract in the spec, ask what actually
guarantees it.

Common failure patterns:

- "Applied before next step" — what enforces the ordering? Name the mechanism
  (FIFO channel, mutex, actor mailbox)
- Check-then-act races — flag check and subsequent park must be atomic or use
  a permit model (e.g. tokio `Notify::notified()` stored before flag check)
- "Best-effort drop" — confirm the drop is truly silent and not a correctness
  issue
- Shared mutable state — confirm every writer holds the same lock or goes
  through the same serialization point

### 5. Detect scope gaps

Specs underestimate scope by leaving hard parts as comments or "TBD". Find
every placeholder and assess whether it hides a blocking decision.

Signals:
- `// via callback or IPC` — unspecified cross-boundary mechanism
- `// TBD` or `// TODO` on a load-bearing path
- "out of scope" on something the in-scope code depends on
- A function called in a sketch that is never defined

For each gap: is it truly deferrable, or does the in-scope work depend on a
decision that hasn't been made?

Also check for **issue interaction**: two individually-blocking issues sometimes
imply a third, deeper decision the spec hasn't made. When two issues touch the
same code path (e.g. an undefined function and an unhandled error type both in
the hot loop), ask whether fixing them independently is coherent or whether they
require a shared decision first (e.g. the error model for the entire path).

Distinguish two interaction patterns:
- **Shared decision**: two issues that can't be fixed independently because
  they both depend on a design choice not yet made. Fix the decision first,
  then both issues resolve as consequences.
- **Shared root cause**: two issues that are symptoms of the same underlying
  abstraction gap. Fixing either symptom alone either won't compile or leaves
  the other issue latent. The fix must be proposed at the root — one level up
  from both symptoms — not at each symptom independently. Signal: fixing
  issue A requires the same change as fixing issue B, or fixing A makes B
  unreachable.

### 6. Verify numerical and mathematical claims

Re-derive from first principles rather than trusting the spec's derivation.

- For gradient formulas: write out the index contraction explicitly
- For algorithms: run a small example mentally (3-element input is usually
  enough to catch off-by-one errors or wrong accumulation order)
- For tolerances: check whether the stated precision is achievable given
  floating-point accumulation order and hardware differences

### 7. Check diagrams against prose

Diagrams are first-class spec artifacts and drift from prose after design
decisions change. A diagram written before a decision was made and not updated
after is a contradiction waiting to be implemented.

For every diagram in the spec:
- Find the prose section that describes the same component or flow
- Confirm every node, edge, and label in the diagram matches the prose
- Pay special attention to diagrams near the top of the spec — they are written
  first and updated last

A diagram that contradicts the prose is a blocking issue: an implementer reading
top-to-bottom will implement the diagram, not the prose.

### 8. Cross-reference between documents

A spec doesn't exist in isolation. Read the design doc, the spec, the source,
and the backlog/roadmap together. Inconsistencies only appear when holding
multiple documents simultaneously.

Check:
- Method signatures defined in one doc and called in another — do they match?
- Status claims ("item X is done") — does the source confirm it?
- Deletion/migration timing — is the thing being deleted still needed by
  something that survives?
- Dependency ordering — does the stated prerequisite actually unblock the work?

### 9. Audit pseudocode for language and precedence

Pseudocode that mixes language conventions or uses ambiguous notation is a
spec bug — the implementer must guess the intent.

Check:
- Named-argument syntax (`beta=0.0`) is Python, not Rust — flag if the target
  language is different
- Operator precedence in arithmetic expressions — add explicit parentheses
  wherever evaluation order affects correctness (e.g. `y / N @ E` vs
  `(y / N) @ E`)
- Uninitialized variables used with `+=` — flag as initialization bug
- Any expression that is valid in one language but a type error or wrong
  behavior in another

Fix: pseudocode must either declare its language or use unambiguous notation.
When in doubt, add parentheses and explicit types.

### 10. Separate decisions from deliberation

A spec should contain decisions, not the reasoning process that produced them.
Deliberation embedded mid-spec — "Wait — this duplicates state. That defeats
the purpose." followed by a correction — means an implementer reading linearly
hits a contradiction before its resolution.

Check:
- Any narrative that presents a wrong approach before the right one
- Any "actually" or "wait" or "correction" mid-section
- Resolved design questions that appear inline rather than in a dedicated section

Deliberation belongs in a `## Resolved design questions` section or a separate
ADR. The resolution is valuable; the path to it is not.

Also check that resolved decisions are applied consistently everywhere —
a decision recorded in `## Resolved design questions` that contradicts a
diagram, a signature, or a pseudocode sketch elsewhere in the same document
is a blocking issue (see checks 7 and 9).

## Output format

### Per-issue format

For each issue found, state:

1. **What** — the specific claim, line, or interface that is wrong or incomplete
2. **Why** — the concrete evidence (source line, counter-example, cross-doc mismatch)
3. **Severity** — blocking (must fix before execution) or advisory (worth fixing, not blocking)

Report issues only. Do not summarize what is correct. If no issues are found,
say so in one sentence.

### After all issues: summary and action plan

Close the review with two sections.

**Summary** — one short paragraph. State how many blockers and advisories were
found, whether any interact (and what shared decision they require), and whether
the spec is ready to execute or needs revision first. Write for the person who
will decide whether to proceed — not for the implementer.

**Before execution** — a flat numbered list of the concrete actions required,
most impactful first. Each item is one sentence: what to change and where.
Mechanical fixes (rename, add parameter, update tolerance) are listed as-is.
Design decisions are flagged explicitly: "Decide X before fixing Y and Z" —
because they cannot be resolved by an implementer alone.

Example closing:

> The spec has 5 blockers and 2 advisories. Issues 1 and 2 interact — both sit
> on the T-loop hot path and share an unresolved error model decision. The spec
> is not ready to execute until that decision is made explicit.
>
> Before execution:
> 1. Decide the T-loop error model — does a GPU error abort the step, the
>    sequence, or the run? (resolves issues 1 and 2)
> 2. Fix `val_indices` — add `data_len: usize` parameter or change to `&self`
> 3. Wrap `BdhCoreGpu::new` with `.ok_or_else(|| ...)` in the wiring sketch
> 4. Remove `[l]` from `Dx[l][h]` in the parameter shape table; delete
>    "Rust must handle per-layer" annotation
> 5. Update BACKLOG.md parity tolerance from `1e-3` to `1e-2`
> 6. Move lines 296–302 deliberation to `## Resolved design questions`

## What this skill does not do

- Does not execute code or run tests — findings are static
- Does not assess whether the design goal is the right goal
- Does not replace a second-model review (see `oracle` skill) for hard
  architectural decisions
