# spec.md — coding notes process

The authority for how notes in this project are written, structured, and reviewed. It operationalizes the rules in [CLAUDE.md](./CLAUDE.md) and the evidence in [_research-fast-review-notes.md](./_research-fast-review-notes.md). If this spec and CLAUDE.md ever disagree, CLAUDE.md (the constitution) wins.

## Goal

Produce notes that let a reader **rebuild a coding concept from memory, fast, under exam or interview pressure**. A note is a *retrieval cue*, not a reference page. Success is measured by recall, not by coverage: the reader answers a prompt from memory and reconstructs the concept correctly. Every design decision below exists to serve that one outcome — because the only techniques with strong evidence (self-testing and spaced review) act *through* the note, not on it.

## Audience assumption

Write for a **working programmer**: assume fluency with general programming (variables, loops, functions, arrays, pointers, recursion, and the idea of Big-O). Do **not** re-explain those. Define only terms that are specific to the concept at hand (e.g. "chaining", "BST invariant", "stable sort", "memoization"). This is the floor for the "define on first use" rule — at or above it, define; below it, assume.

## Process input and output

- **Input.** A flat list of concept names that you (the requester) provide — e.g. `quicksort, hash table, BFS`. The writer authors one note per name; they do not choose the topics.
- **Output.** One Markdown file per note, plus a short **batch manifest** returned to the requester listing: files created, any concept that was split (see Granularity), and any note flagged low-confidence (see Correctness).
- **File naming.** Kebab-case of the concept name plus `.md` — `Hash table` → `hash-table.md`. Sub-notes from a split use `parent-suffix.md` — e.g. `quicksort.md`, `quicksort-partition.md`.

## The exact structure of one note

Each note is a single Markdown file copied from [_template.md](./_template.md), in this fixed order. The heading and label strings below are **literal and exact** — same casing and spelling every time, so the pack stays uniform and greppable:

1. **Title** — `# <Concept name>`. The concept's name, nothing else.
2. **Answer line** — one plain sentence directly under the title stating the concept. This is the lead; it comes before any context.
3. **`## Detail`** — a few lines of plain-language explanation. Every term above the audience floor is defined the first time it appears. This section carries the understanding, not just facts.
4. **`## Minimal example`** *(optional)* — one fenced code block holding the smallest example that shows the concept, immediately followed by a single `Why: <…>` line. The `Why:` names the one detail worth testing (an edge case, a common bug, an invariant) — never a restatement of the code. Omit the entire section when code is not the clearest cue.
5. **`## Recall`** — exactly one prompt, blockquoted, obeying the recall-prompt rule below.

Nothing else appears in a note: no summary, no "see also" dumps, no second example.

### Code language

Default to **Python** for all code examples. Switch languages only when the concept *is* language-specific — i.e. the note is about a feature that exists only in that language (e.g. "JavaScript closures" → JavaScript, "Rust ownership" → Rust). Algorithm and data-structure notes stay in Python. When in doubt, Python.

### The recall-prompt rule

The recall prompt is the linchpin of "revise from cold." It must:

- Ask **why / how / when**, not "what is X" — it targets a mechanism, cause, or trade-off.
- Be answerable **only from this note's Detail and example** — nothing external required, nothing required left out.
- **Not** be a yes/no question and **not** answerable in a single word.

## Requirements

- **One screen.** The whole note fits on one screen — concretely, it fits a 13-inch laptop at the editor's default font size with no scrolling. (This is device- and zoom-dependent; treat it as the working ceiling, not a precise byte count.) If it doesn't fit, split it — never shrink or cram.
- **Answer first.** The answer line precedes all context.
- **Exactly one recall prompt**, and it is the last thing in the file.
- **Define on first use.** No undefined jargon above the audience floor.
- **Minimal code only.** If a code block exists, it is the minimal example and carries exactly one `Why:` line.
- **Plain language over cleverness.**
- **One concept per file.** One file = one note = one concept.
- **Done bar.** A note is done when it passes the acceptance checklist below. (The deeper "rebuildable from cold memory" test happens later, during spaced review — see CLAUDE.md — not at write time.)

## Granularity

One listed name produces **one note** by default. If that concept cannot meet the one-screen requirement, split it into named sub-notes (`parent-suffix.md`), each a complete note in its own right, and record the split in the batch manifest. Do not split a concept that fits, and do not merge several listed names into one note. If a concept is too big to fit *and* has no clean split, flag it in the manifest as "needs re-scoping" rather than cramming it.

## Correctness

The acceptance checklist verifies **structure**, not factual accuracy. The writer must additionally flag any note they are **not confident is correct** — an unfamiliar concept, a detail they couldn't verify, a "why" they're unsure of. Flagged notes are still delivered, but listed in the batch manifest as **low-confidence** so the requester can fact-check them before revising from them. Silent guessing is the failure mode this prevents.

## Edge cases (how the format bends without breaking)

- **A concept with no code.** Delete the entire `## Minimal example` section. Title, answer line, `## Detail`, and `## Recall` still stand on their own. Prose-only is the *normal* form for definitions and mental models — never invent code to fill the slot.
- **Three ways to do one thing.** Do not stack three examples in one note (that breaks "minimal" and "one screen"). Default to splitting: write one note per way, and let each recall prompt point at when to reach for that way. Only when the *choice between them* is itself the concept, collapse them into a single comparison note whose Detail is a short comparison and whose code block, if any, shows only the deciding difference — and only if it still fits on one screen.
- **An error worth remembering.** Title it as the failure ("`<symptom>` error"), not a feature. The answer line states the cause in one sentence. If a code block appears, it shows the *minimal reproduction*, and the `Why:` line states the fix or the guard that prevents it. The recall prompt asks for the cause or the fix, not the error's name.

## Out of scope

- Note *content* — no concepts are authored here; this spec defines only format and process.
- Topic selection — the requester supplies the concept list; the writer does not decide what to cover.
- Tooling, flashcard apps, spaced-repetition software, or automation. The review protocol is a human habit (see CLAUDE.md), not a build step.
- Any build, test, or run pipeline. This is a notes project; there is no code to compile.
- Comprehensive/"second textbook" coverage, cheat-sheets, and multi-concept summary pages — explicitly rejected as archive-not-cue.
- Aesthetic styling (fonts, colors, decorative diagrams) beyond plain Markdown.

## Acceptance criteria

A note is accepted when **all** structural checks hold. These are verifiable by the writer at write time — no memory test required:

- [ ] Fits on one screen (13″ laptop, default font, no scroll).
- [ ] Opens with a one-sentence answer line under the title, before any context.
- [ ] Ends with exactly one recall prompt that obeys the recall-prompt rule (why/how/when, answerable only from the note, not yes/no or one-word).
- [ ] Every term above the audience floor is defined at first use.
- [ ] A code block, if present, is minimal, in the right language, and followed by exactly one `Why:` line naming a testable detail (not a restatement).
- [ ] Covers exactly one concept.
- [ ] **Proxy for the done bar:** every key term in the answer line also appears in the Detail/example, and nothing needed to answer the recall prompt lives outside the note.

A note is **rejected** if it leads with context, lacks a recall prompt, includes code without a `Why:`, stacks multiple examples, exceeds one screen, or reads as a reference page rather than a cue.

Separately from acceptance, a note is **flagged (not rejected)** and noted in the manifest when the writer is unsure of its factual correctness.

