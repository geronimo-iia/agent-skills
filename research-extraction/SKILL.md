---
name: research-extraction
description: >-
  Deep extraction of research corpora into structured knowledge documents using
  a Workflow-driven subagent/reviewer pattern. Use when you have raw source
  documents (theses, papers, reports) and need structured extraction across
  multiple axes (architecture, messages, algorithms, forms, etc.) with
  confidence-annotated claims, cross-document tracing, and reviewer-gated
  progression. Do NOT use for single-paper analysis — use research-paper instead.
metadata:
  version: "0.2.0"
---

# Research Extraction

Multi-axis, confidence-annotated extraction from a research corpus using a
**Workflow** that fans out extractor subagents and gates progression through
a reviewer agent after each axis.

## When to use

- Multiple raw source files (theses, papers, reports) covering one system
- Claims must be traceable to exact source sections with confidence markers
- Extraction spans multiple axes too large for one context window
- You want reviewer-gated, disk-persisted progression (not manual session seeds)

## Core architecture

```
Workflow
  phase("Step 0")
    → extractor agent: reads ALL sources, writes reading summary + working memory dump
    → reviewer agent: checks summary completeness, returns confirmed facts JSON

  phase("Axis N")   [sequential, one per axis]
    → extractor agent: reads seed (confirmed facts from prior phases), writes extract-<axis>.md
    → reviewer agent: runs checklist, returns {pass: bool, issues: string[], confirmed_facts: ...}
    → if !pass: re-run extractor with issues until pass (max 2 retries)

  phase("Formalization")
    → extractor agent: reads all confirmed extract-*.md, produces code sketches
    → reviewer agent: checks sketch coverage
```

Each phase writes its output to disk before the next begins.
Reviewer is a **separate agent** — independent read of the output file, no shared context with extractor.

## Invoking the skill

When the user says "run research extraction on <corpus>", execute this workflow:

```javascript
// In main agent — invoke Workflow tool with this script

export const meta = {
  name: 'research-extraction',
  description: 'Multi-axis extraction from research corpus with reviewer gating',
  phases: [
    { title: 'Step 0', detail: 'Reading summary + working memory dump' },
    { title: 'Architecture', detail: 'extract-architecture.md' },
    { title: 'Messages', detail: 'extract-messages.md' },
    { title: 'Algorithms', detail: 'extract-algorithms.md' },
    { title: 'Forms', detail: 'extract-forms.md' },
    { title: 'Formalization', detail: 'Code sketches for all SKETCH NEEDED markers' },
  ],
}

// args = {
//   sources: string[],          // absolute paths to raw source files
//   kb: string[],               // absolute paths to knowledge base files to cross-ref
//   outputDir: string,          // where to write extract-*.md files
//   axes: {                     // per-axis config (order = execution order)
//     name: string,             // e.g. "Architecture"
//     outputFile: string,       // absolute path for this axis output
//     extractionSpec: string,   // what to extract (H2/H3 structure, tables, etc.)
//   }[],
// }

const CONFIDENCE_RULES = `
Every non-trivial claim carries one of three markers placed after the source citation:

| Marker | Meaning |
|---|---|
| [DIRECT] | Verbatim or near-verbatim — copy exact passage into fenced quote block |
| [INFERRED] | Derived from 2+ passages — name all exact section numbers + one-sentence reasoning |
| [SPECULATIVE] | Not grounded in specific passage — follow with > ⚠ SPECULATIVE: block |

Rules:
- [SPECULATIVE] never in a table cell without > ⚠ SPECULATIVE: block immediately below
- [INFERRED] requires exact section numbers — if unavailable, downgrade to [SPECULATIVE]
- [DIRECT] requires exact quoted passage in fenced quote block

Divergence/absence markers:
- > ⚠ DIVERGES FROM KB: — contradicts or extends the knowledge base
- > ✦ NEW: — not present in knowledge base
- > ∅ NOT FOUND IN SOURCES: — source is silent (do not omit — absence is data)
`

const REVIEWER_CHECKLIST = `
Reviewer checklist — return JSON {pass: bool, issues: string[]}:
- Every H2 section has at least one [DIRECT] or [INFERRED] citation
- No [SPECULATIVE] claim without > ⚠ SPECULATIVE: block
- No [INFERRED] claim missing exact source section numbers
- Every silent extraction point marked > ∅ NOT FOUND IN SOURCES:
- All DIVERGES FROM KB and NEW flags present where needed
- Cross-document data-flow table present and complete at end of document
- No code sketches outside formalization pass section (mark <!-- SKETCH NEEDED: ... --> instead)
- File written to disk and non-empty
`

const RESULT_SCHEMA = {
  type: 'object',
  properties: {
    pass: { type: 'boolean' },
    issues: { type: 'array', items: { type: 'string' } },
    confirmed_facts: { type: 'string' },   // markdown block — facts to carry forward
    confirmed_absences: { type: 'string' }, // markdown block — sources silent on this axis
    divergences: { type: 'string' },        // markdown block — DIVERGES FROM KB / NEW flags
  },
  required: ['pass', 'issues'],
}

// ── Phase 0: Reading summary ──────────────────────────────────────────────────
phase('Step 0')

const sourcePaths = args.sources.join('\n  ')
const kbPaths = (args.kb || []).join('\n  ')

let step0Result = null
let step0Attempts = 0

while (!step0Result?.pass && step0Attempts < 3) {
  step0Attempts++

  const issueContext = step0Result?.issues?.length
    ? `\n\nPrevious attempt had these issues — fix them:\n${step0Result.issues.map(i => `- ${i}`).join('\n')}`
    : ''

  await agent(`
You are a research extraction assistant. Read ALL source documents listed below.
Write TWO files to disk, then stop. Do NOT begin any extraction axis document yet.

## Source documents — read ALL before writing anything
  ${sourcePaths}

## Knowledge base — cross-reference every claim
  ${kbPaths}

## File 1: ${args.outputDir}/step0-reading-summary.md
One paragraph per source file containing:
- What the source covers and its scope
- Any immediate contradictions between sources
- Whether the source is silent on any major extraction axis

## File 2: ${args.outputDir}/step0-working-memory-dump.md
A comprehensive dump of ALL facts, definitions, agent names, message types,
algorithms, equations, and structural details found across all sources.
Organize by source file. Mark every fact with its source section number.
This file is the seed for all subsequent extraction agents.

${CONFIDENCE_RULES}

Context window discipline:
- Write both files to disk before stopping.
- If context usage exceeds 70%, write what you have with ∅ NOT FOUND IN SOURCES
  placeholders and stop — do not continue past 70%.

${issueContext}
  `, { label: `step0-extractor (attempt ${step0Attempts})`, phase: 'Step 0' })

  step0Result = await agent(`
You are a reviewer for a research extraction workflow.

Read these two files:
  ${args.outputDir}/step0-reading-summary.md
  ${args.outputDir}/step0-working-memory-dump.md

Check:
- Reading summary has one paragraph per source file
- Each paragraph states scope, contradictions noticed, and silent axes
- Working memory dump is comprehensive — has named entities, message types, equations,
  agent names, algorithm names with section numbers
- Both files are non-empty and written to disk

${REVIEWER_CHECKLIST}

Also extract into confirmed_facts: a markdown summary of the most important facts
from the working memory dump, organized by topic. This will seed the axis agents.
  `, { label: 'step0-reviewer', phase: 'Step 0', schema: RESULT_SCHEMA })
}

if (!step0Result?.pass) {
  log('Step 0 failed after 3 attempts — stopping. Check output files for issues.')
  return { status: 'failed', phase: 'Step 0', issues: step0Result?.issues }
}

log('Step 0 confirmed ✓')

// ── Axis phases: sequential, reviewer-gated ───────────────────────────────────

let carriedFacts = step0Result.confirmed_facts || ''
let carriedAbsences = ''
let carriedDivergences = ''
const completedAxes = []

for (const axis of args.axes) {
  phase(axis.name)

  let axisResult = null
  let axisAttempts = 0

  while (!axisResult?.pass && axisAttempts < 3) {
    axisAttempts++

    const issueContext = axisResult?.issues?.length
      ? `\n\nPrevious attempt issues — fix all of them:\n${axisResult.issues.map(i => `- ${i}`).join('\n')}`
      : ''

    await agent(`
You are a research extraction assistant continuing a multi-session extraction.
Prior phases are complete. Do NOT re-read source files. Use only the facts below.

## Your only task
Write extraction document for axis: ${axis.name}
Output file: ${axis.outputFile}
Write to disk. Stop after writing.

## Confirmed facts from prior phases
${carriedFacts}

## Confirmed absences (sources silent on these topics)
${carriedAbsences || 'None recorded yet.'}

## Confirmed divergences from KB
${carriedDivergences || 'None recorded yet.'}

## What to extract for this axis
${axis.extractionSpec}

## Confidence rules (mandatory)
${CONFIDENCE_RULES}

## Format rules
- H1 title: Extraction — ${axis.name}
- Blockquote preamble: one sentence stating what this document extracts and which sources it is grounded in
- H2 per major concept, H3 per sub-concept
- Source attribution on every non-trivial claim: [source §N.N] [DIRECT|INFERRED|SPECULATIVE]
- For [DIRECT]: copy exact passage into fenced quote block
- Tables for mappings, parameter lists, comparisons
- End with cross-document data-flow table:
  | Data object | Produced by | Consumed by | Document | Section |
- No code sketches — mark <!-- SKETCH NEEDED: <reason> --> for formalization pass

## Context window discipline
Write to disk before stopping. If context > 70%, write with ∅ NOT FOUND IN SOURCES
placeholders and stop.

## Previously completed axes (cross-reference these)
${completedAxes.map(a => `- ${a.name}: ${a.outputFile}`).join('\n') || 'None yet.'}

${issueContext}
    `, { label: `${axis.name}-extractor (attempt ${axisAttempts})`, phase: axis.name })

    axisResult = await agent(`
You are a reviewer for a research extraction workflow.

Read the extraction document that was just written:
  ${axis.outputFile}

Also read the confirmed working memory dump for reference:
  ${args.outputDir}/step0-working-memory-dump.md

${REVIEWER_CHECKLIST}

Also extract:
- confirmed_facts: all confirmed facts from this document (for subsequent axes)
- confirmed_absences: all ∅ NOT FOUND IN SOURCES entries
- divergences: all DIVERGES FROM KB and NEW entries
    `, { label: `${axis.name}-reviewer`, phase: axis.name, schema: RESULT_SCHEMA })
  }

  if (!axisResult?.pass) {
    log(`${axis.name} failed after 3 attempts — stopping.`)
    return { status: 'failed', phase: axis.name, issues: axisResult?.issues }
  }

  // Carry confirmed facts forward
  carriedFacts += `\n\n### ${axis.name}\n${axisResult.confirmed_facts || ''}`
  carriedAbsences += `\n\n### ${axis.name}\n${axisResult.confirmed_absences || ''}`
  carriedDivergences += `\n\n### ${axis.name}\n${axisResult.divergences || ''}`
  completedAxes.push(axis)

  log(`${axis.name} confirmed ✓`)
}

// ── Formalization pass ────────────────────────────────────────────────────────
phase('Formalization')

const axisFiles = args.axes.map(a => `  ${a.outputFile}`).join('\n')

let formResult = null
let formAttempts = 0

while (!formResult?.pass && formAttempts < 3) {
  formAttempts++

  const issueContext = formResult?.issues?.length
    ? `\n\nPrevious attempt issues:\n${formResult.issues.map(i => `- ${i}`).join('\n')}`
    : ''

  await agent(`
You are a research extraction assistant performing the formalization pass.
All extraction axes are confirmed. Read only the extraction documents below —
do NOT re-read raw sources.

## Extraction documents to read
${axisFiles}

## Your task
Find every <!-- SKETCH NEEDED: <reason> --> placeholder across all documents.
For each placeholder, produce the requested code sketch (Rust struct, enum,
function signature, or pseudocode) in a new section at the end of the same file.

Each sketch must:
- Cite the claim(s) it formalizes with section references and confidence markers
- Appear under a ## Rust Sketches (formalization pass) section at end of the file
- Be marked with its confidence: [DIRECT], [INFERRED], or [SPECULATIVE]
- Use fenced rust blocks for Rust, fenced text blocks for pseudocode

Do not modify any other content in the extraction documents.
Write all changes to disk before stopping.

${issueContext}
  `, { label: `formalization-extractor (attempt ${formAttempts})`, phase: 'Formalization' })

  formResult = await agent(`
You are a reviewer for the formalization pass.

Read all extraction documents:
${axisFiles}

Check:
- Every <!-- SKETCH NEEDED: ... --> placeholder has a corresponding sketch in
  ## Rust Sketches (formalization pass) at the end of its file
- Each sketch cites the claim it formalizes with section reference
- Each sketch carries a confidence marker [DIRECT], [INFERRED], or [SPECULATIVE]
- No sketches appear outside the formalization pass section
- Files are written to disk

${REVIEWER_CHECKLIST}
  `, { label: 'formalization-reviewer', phase: 'Formalization', schema: RESULT_SCHEMA })
}

if (!formResult?.pass) {
  log('Formalization failed after 3 attempts.')
  return { status: 'failed', phase: 'Formalization', issues: formResult?.issues }
}

log('Formalization confirmed ✓')

// ── Final summary ─────────────────────────────────────────────────────────────
return {
  status: 'complete',
  files: [
    `${args.outputDir}/step0-reading-summary.md`,
    `${args.outputDir}/step0-working-memory-dump.md`,
    ...args.axes.map(a => a.outputFile),
  ],
  divergences: carriedDivergences,
  absences: carriedAbsences,
}
```

## args shape

Pass `args` to the Workflow tool as a JSON object:

```json
{
  "sources": [
    "/path/to/corpus/thesis.txt",
    "/path/to/corpus/paper2.txt"
  ],
  "kb": [
    "/path/to/kb/architecture.md",
    "/path/to/kb/theoretical-foundations.md"
  ],
  "outputDir": "/path/to/design/extract",
  "axes": [
    {
      "name": "Architecture",
      "outputFile": "/path/to/design/extract/extract-architecture.md",
      "extractionSpec": "Extract: system boundaries, agent taxonomy, cognitive levels, ontology, systemic loop equations, supervision model."
    },
    {
      "name": "Messages",
      "outputFile": "/path/to/design/extract/extract-messages.md",
      "extractionSpec": "Extract: all named message types (table: name/sender/receiver/payload/trigger), message flow per cognitive level, control messages, sensor/effector messages, sequencing constraints."
    },
    {
      "name": "Algorithms",
      "outputFile": "/path/to/design/extract/extract-algorithms.md",
      "extractionSpec": "Extract: all named algorithms with pseudocode, parameters table, complexity, which agent runs it, online vs offline. Required: morphological form computation, form distance, objective score, PES decision, SOKM if present, attention weight update, emotional state classification."
    },
    {
      "name": "Forms",
      "outputFile": "/path/to/design/extract/extract-forms.md",
      "extractionSpec": "Extract: precise mathematical definition of morphological form, form space topology, target forms, emotional form classification, form evolution, level-1 histogram, level-2 chunk pattern, level-3 compositional form."
    }
  ]
}
```

Adjust `axes` array to match your corpus. Add or remove axes freely.

## Confidence annotation quick reference

| Situation | Marker | Required extra |
|---|---|---|
| Verbatim from source | `[DIRECT]` | Fenced `quote` block with exact text |
| Derived from 2+ sections | `[INFERRED]` | All section numbers + one-sentence reasoning |
| Plausible, not grounded | `[SPECULATIVE]` | `> ⚠ SPECULATIVE:` block below |
| Source silent | — | `> ∅ NOT FOUND IN SOURCES:` + which sources |
| Contradicts KB | — | `> ⚠ DIVERGES FROM KB:` + discrepancy |
| Not in KB | — | `> ✦ NEW:` + the new information |

## Common mistakes

**Extractor re-reads sources in axis phase**
→ Seed prompt says "Do NOT re-read source files". Reviewer checks for this.

**[INFERRED] without section numbers**
→ Reviewer flags it. Extractor downgrades to [SPECULATIVE].

**Sketches during extraction phase**
→ Reviewer flags. Extractor replaces with `<!-- SKETCH NEEDED: ... -->`.

**Reviewer shares context with extractor**
→ Reviewer is always a separate `agent()` call — never inline with extractor.

**Proceeding to next axis on failed review**
→ Workflow loop retries up to 3 times then halts with `status: 'failed'`.
