# AGENTIC_USE — agentic_use (format spec v1)

> This repo defines a documentation format. Your output here is an
> **AGENTIC_USE.md document** — so by the spec's own §5 this file takes the
> DSL-variant shape: the thing you emit is the language. It does NOT contain
> tooling, a linter, or a generator; there is nothing to install and nothing
> to import.

**Output rules:** when asked to author or review an AGENTIC_USE.md, emit only
the section vocabulary in §2 — the list is **closed**, do not invent sections.
Prefer three real anti-patterns over ten invented ones. Every code block you
write must run.

---

## 1. Repo structure

```
agentic_use/
├── README.md      ← the specification; the authority on every rule
├── TEMPLATE.md    ← fill-in skeleton; copy this to start a new file
├── LICENSE        ← MIT
└── examples/
    ├── level-0-framework.md  ← full skeleton, real (pirn)
    ├── level-1-package.md    ← child assuming its parent, real (pirn_signal)
    ├── level-2-leaf.md       ← core five only, ~100 lines, real
    └── dsl-variant.md        ← §5 variant, illustrative
```

**Which to open:** authoring from scratch → `TEMPLATE.md`. Deciding what a
section should contain → the matching `README.md` section. Matching house style
→ the example at your level. Read one example, not four.

---

## 2. Section vocabulary

The complete list. Order is fixed. `[CORE]` = required at every level,
including leaves.

| Section | Level | Carries |
|---|---|---|
| Title + thesis | all | One sentence, including an explicit **does NOT** clause |
| Mental model `[CORE]` | all | Vocabulary and object lifecycle, 2–4 paragraphs |
| Install | opt | Only if a non-default extra/dependency/credential is needed |
| Source map `[CORE]` | all | Annotated tree — annotated by *caller use*, not contents |
| Canonical pattern `[CORE]` | all | Shortest complete runnable example, expected output inline |
| Extension points | 0–1 | Per subclassable type: Contract / Must not / example |
| Anti-patterns `[CORE]` | all | Three-line entries (§4 below) |
| Constraints and gotchas `[CORE]` | all | Flat bullets: bold claim, consequence, remedy |
| Worked examples | 0–1, opt | Realistic end-to-end, including a failure path |
| Quick reference `[CORE]` | all | `\| Task \| How \|` — tasks phrased as agent intent |
| Child index | if children | Links to child guides; must resolve |
| Footer | all | `*Generated for agent use. Covers <unit> <version>.*` |

Omit an inapplicable section entirely. **Never emit a stub** — it spends
context and returns nothing.

---

## 3. Minimal valid document

A leaf file is the smallest legal AGENTIC_USE.md: thesis, the five `[CORE]`
sections, footer. [examples/level-2-leaf.md](examples/level-2-leaf.md) is a real
one at 96 lines. Skeleton:

```markdown
# AGENTIC_USE — <unit>

> <what it is> — it does NOT <what it is mistaken for>.
> Assumes [../AGENTIC_USE.md](../AGENTIC_USE.md) has been read.

## Mental model
<2-4 paragraphs, bold each term on first use>

## Source map
<annotated tree>

## Canonical pattern
<complete runnable block, expected output in a trailing comment>

## Anti-patterns
**Wrong:** <…> **Instead:** <…>

## Constraints and gotchas
- **<claim>**: <consequence>. <remedy.>

## Quick reference
| Task | How |

*Generated for agent use. Covers <unit> <version>.*
```

---

## 4. Authoring method

1. **Write the thesis first**, including the *does NOT* half. If you cannot
   state what the unit is not, you do not understand its boundary yet.
2. **Draft Mental model and Source map.** If the source map will not fit one
   screen, split the level now rather than after writing 400 lines.
3. **Write the canonical pattern and run it.** Not "review it" — run it.
4. **Fill anti-patterns from observed mistakes only** — code review, bug
   reports, watching an agent fail. Three real beats ten imagined, because the
   imagined ones teach an agent to fear things that do not happen.
5. **Quick reference last.** It is a summary; summarising early locks in a
   structure you have not validated.
6. **Add children only where the mental model genuinely diverges** — not
   because a package is large. Uniform-and-large stays one file.

**Reviewing** an existing file inverts this: check every code block runs, every
quoted error string still matches the source, every child link resolves, and
every section would change what an agent writes. Cut what would not.

---

## 5. Anti-patterns

### Writing the file from the source code alone

**Looks right because:** the code is the ground truth, and reading it yields a
complete, accurate picture of the API.
**Wrong because:** it produces an API reference — exhaustive, evenly weighted,
and silent on which 5% of the surface an agent gets wrong. The Anti-patterns
section, the highest-value part of the format, cannot be derived from source at
all. It comes from watching things fail.
**Do instead:** write from the code *plus* a record of real mistakes. If you
have no such record, ship with three anti-patterns and add to them as review
catches things.

### Describing behaviour instead of quoting the error

**Looks right because:** "knots are immutable after construction" is true,
concise, and reads well.
**Wrong because:** an agent that has already generated the mutation cannot map
its traceback back to your sentence. The error string is the join key between
your doc and the failure the developer is staring at.
**Do instead:** quote the real message and say when it fires — "raises
`AttributeError` from `__setattr__`", "raises `TypeError` at class-definition
time, before any instance exists".

### Padding a leaf file to hit a length target

**Looks right because:** the spec quotes ranges per level, and a 90-line file
looks thin next to them.
**Wrong because:** the ranges are ceilings and rough expectations for
substantial units, not quotas. Padding adds sections that do not change
generated code, and the file competes for context with the code the agent is
actually writing.
**Do instead:** let the unit set the length. This file is ~180 lines at level 0
because the repo is four documents; that is correct, not thin.

---

## 6. Constraints and gotchas

- **README.md is the authority**: where this file and the spec disagree, the
  spec wins and this file is the bug. Fix it here rather than working around it.
- **`main` is protected**: 1 approving review, linear history, no force-push,
  no deletion. Changes land by PR — a direct push to `main` is rejected.
- **Examples are copied verbatim from pirn, not authored here**: `level-0`,
  `level-1`, and `level-2` are real files under MIT from
  [pirn](https://github.com/snoodleboot-io/pirn), carrying only an added
  provenance header. Do not "improve" them — their value is that they are in
  production use. `dsl-variant.md` is illustrative and may be edited freely.
- **The section list is closed**: adding a section to a downstream
  AGENTIC_USE.md forks the format. Propose it here by PR instead, so every
  adopter gets it.
- **Relative links drift silently**: a dead child link is invisible to a human
  skimming the rendered page and fatal to an agent trying to load the child.
  Verify paths resolve on every restructure — this has already happened once in
  the wild (see README §6).

---

## 7. Quick reference

| Task | How |
|------|-----|
| Start a new AGENTIC_USE.md | copy [TEMPLATE.md](TEMPLATE.md), replace `<PLACEHOLDERS>`, delete the HTML comments |
| Decide if a section is required | §2 table — `[CORE]` is required at every level |
| Write a leaf file | thesis + five `[CORE]` sections + footer; see [examples/level-2-leaf.md](examples/level-2-leaf.md) |
| Format an anti-pattern | `**Looks right because:** … **Wrong because:** … **Do instead:** …` |
| Decide whether to split a level | split when the mental model diverges or the source map exceeds one screen |
| Document a language the agent emits | use the §5 variant — declare the vocabulary **closed**, state the output contract first |
| Link a child guide | child index table at the parent's end; child opens with a parent pointer |
| Decide what to cut | anything that would not change what the agent writes |

---

*Generated for agent use. Covers agentic_use format spec v1.*
