# PROCESS.md — how to run a note batch

The step-by-step procedure for turning a concept list into notes. This is the *how*; [spec.md](./spec.md) is the *why* and the authority. If anything here seems to conflict with the spec, the spec wins (and [CLAUDE.md](./CLAUDE.md) wins over the spec).

## Input

A flat list of concept names from the requester — e.g. `quicksort, hash table, BFS`. You write one note per name. You do **not** add, drop, or reinterpret topics.

## Per-note procedure

For each concept name, in order:

1. **Name the file.** Kebab-case the concept + `.md`: `Hash table` → `hash-table.md`.
2. **Copy the template.** Start from [_template.md](./_template.md); never freehand the structure.
3. **Write the answer line.** One plain sentence stating the concept, directly under the title. Lead with it — no context first.
4. **Write `## Detail`.** A few plain-language lines. Audience is a **working programmer**: assume loops, arrays, functions, pointers, recursion, Big-O; define only terms specific to this concept, on first use.
5. **Write `## Minimal example` (or delete it).** If code is the clearest cue, include one minimal block + one `Why:` line naming the single detail worth testing. Default to **Python**; switch language only when the concept *is* language-specific. If code isn't the clearest cue, delete the whole section.
6. **Write `## Recall`.** One blockquoted prompt obeying the recall-prompt rule (see gate below).
7. **Run the self-check gate.** Do not consider the note done until every box passes.

## Self-check gate (per note)

Verifiable now, at write time — no memory test required:

- [ ] Fits one screen (13″ laptop, default font, no scroll).
- [ ] Opens with a one-sentence answer line, before any context.
- [ ] Headings are exact literals: `## Detail`, `## Minimal example`, `Why:`, `## Recall`.
- [ ] Exactly one `## Recall` prompt, last in the file, that asks **why/how/when** — not "what is X", not yes/no, not one-word — and is answerable **only** from this note.
- [ ] Every term above the working-programmer floor is defined at first use.
- [ ] Any code block is minimal, in the right language, with exactly one `Why:` line that names a testable detail (not a restatement).
- [ ] Covers exactly one concept.
- [ ] **Done-bar proxy:** every key term in the answer line also appears in the Detail/example, and nothing needed to answer the recall prompt lives outside the note.

A note that fails any box is fixed or split before delivery.

## Split rule

If a note can't meet the one-screen ceiling, split it into named sub-notes — `parent-suffix.md` (e.g. `quicksort.md`, `quicksort-partition.md`) — each a complete note that passes the gate on its own. Record the split in the manifest. If a concept is too big *and* has no clean split, don't cram: flag it "needs re-scoping" in the manifest and leave it for the requester.

## Correctness flag

The gate checks structure, not facts. If you are **not confident a note is factually correct** — unfamiliar concept, an unverified detail, a `Why:` you're unsure of — still deliver it, but mark it **low-confidence** in the manifest so the requester fact-checks it before revising from it. Never guess silently.

## Batch manifest (return this)

After the batch, return one table:

| File | Status | Notes |
|---|---|---|
| `hash-table.md` | ok | — |
| `quicksort.md` | split | split from `quicksort` (with `quicksort-partition.md`) |
| `quicksort-partition.md` | split | sub-note of `quicksort` |
| `raft-consensus.md` | low-confidence | unsure of leader-election detail — please fact-check |
| `distributed-systems` | needs re-scoping | too big to fit, no clean split — please narrow the name |

Status is one of: `ok` · `split` · `low-confidence` · `needs re-scoping`.
