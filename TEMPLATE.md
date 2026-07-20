<!--
AGENTIC_USE.md template.

HOW TO USE
  1. Copy this file to the root of the unit it documents, named AGENTIC_USE.md.
  2. Replace every <ANGLE_BRACKET> placeholder.
  3. Delete sections marked OPTIONAL that do not apply, and delete every
     HTML comment (including this one) as you go. A stub section is worse
     than a missing one — it costs context and returns nothing.
  4. Run every code block before committing.

Spec: https://github.com/snoodleboot-io/agentic_use
Section numbers below refer to that specification.

LEVELS
  Level 0 (framework/repo root) — every section.
  Level 1 (package/domain)      — drop Worked examples if thin.
  Level 2 (leaf area)           — keep only sections marked [CORE].
-->

# AGENTIC_USE — <UNIT NAME> <VERSION>

<!-- §3.0. One sentence. The "does NOT" half is required — it is the cheapest
     way to stop an agent inventing capabilities you do not have. -->

> <UNIT> <does what, in one clause> — it does NOT <the adjacent things it is
> most likely to be mistaken for>.

<!-- Children only. Delete at level 0. -->
> Assumes [../AGENTIC_USE.md](../AGENTIC_USE.md) has been read; this file covers
> only what is additionally true of <UNIT>.

---

## Mental model                                                        <!-- [CORE] §3.1 -->

<!-- 2-4 paragraphs. Establish vocabulary — bold each term on first use; those
     are the words the rest of the file uses. Cover the object lifecycle:
     what the core types are, where wiring happens (constructor vs method vs
     config), what is immutable and when it freezes, what results look like. -->

A **<CORE TYPE>** is <what it is and what it is for>. You <construct it how>.

A **<SECOND TYPE>** is <…>. <When things happen — construction time, run time,
class-definition time.>

---

## Install                                                        <!-- OPTIONAL §3.2 -->

<!-- Only if this unit needs a non-default extra, dependency, or credential.
     Otherwise delete. -->

```bash
<INSTALL COMMAND>
```

---

## Source map                                                          <!-- [CORE] §3.3 -->

<!-- The annotation is the point; a bare tree is worthless. Annotate with what
     a CALLER uses it for, not what it contains. Expand to file level for
     anything a caller touches; collapse internals to one line. One screen max —
     if it does not fit, split the level instead. -->

```
<unit>/
├── <file>          ← <what a caller uses this for>
├── <subdir>/
│   └── <file>      ← <…>
└── <internal>/     ← internal <…>; callers do not touch
```

---

## Canonical pattern                                                   <!-- [CORE] §3.4 -->

<!-- The SHORTEST COMPLETE RUNNABLE example. Imports through to output, with
     the expected result in a trailing comment. No `...` in a block presented
     as complete.

     If there are genuinely distinct construction styles, show them as
     `### A — <style>` / `### B — <style>` and say IN ONE CLAUSE when each is
     preferred. Max three. An agent given alternatives with no selection
     criterion picks arbitrarily. -->

```<lang>
<COMPLETE RUNNABLE EXAMPLE>

<print/assert>   # <EXPECTED OUTPUT>
```

---

## Extension points                                        <!-- OPTIONAL, level 0-1, §3.5 -->

<!-- One subsection per type a caller subclasses or implements. Delete the
     whole section at leaf level. -->

### <TYPE NAME>

**Contract:** subclass `<BASE>`, implement `<EXACT SIGNATURE>`. <What is
required in it.>

**Must not:** <failure case> — <THE ACTUAL ERROR AND WHEN IT FIRES, e.g.
"raises `TypeError` at class-definition time">.

<!-- Quote the real error text. An agent that knows the message can
     self-correct; one told "don't do that" cannot. -->

```<lang>
<MINIMAL EXAMPLE>
```

<Where implementations live and how they are named, if there is a convention.>

---

## Anti-patterns                                                       <!-- [CORE] §3.6 -->

<!-- The highest-value section. Source these from REAL observed mistakes —
     code review, bug reports, watching an agent work. Ship three real ones
     rather than invent ten. Prefer failures that are silent or delayed; an
     error that fires loudly at construction teaches itself.

     Leaf files may compress each entry to:
       **Wrong:** <…> **Instead:** <…> -->

### <The wrong thing, stated as an action>

**Looks right because:** <the plausible reasoning that leads an author here —
this is the recognition key, it lets the agent notice it is currently reasoning
that way; it is not padding>
**Wrong because:** <mechanism: what actually breaks, and how it surfaces>
**Do instead:** <the correct construction>

### <Second anti-pattern>

**Looks right because:** <…>
**Wrong because:** <…>
**Do instead:** <…>

---

## Constraints and gotchas                                             <!-- [CORE] §3.7 -->

<!-- Flat list. Each bullet: bold claim, then consequence and remedy.
     Include hard limits/formats, defaults with non-obvious behaviour,
     platform/backend restrictions, and SECURITY BOUNDARIES — anything that
     executes arbitrary input, deserialises untrusted data, or ships
     unauthenticated must appear here explicitly. -->

- **<Bold claim>**: <consequence>. <Remedy.>
- **<Bold claim>**: <consequence>. <Remedy.>

---

## Worked examples                                          <!-- OPTIONAL, level 0-1, §3.8 -->

<!-- One or two REALISTIC end-to-end scenarios past the toy stage: composition,
     error paths, inspecting results. Show a failure case, not only the happy
     path. Delete if the canonical pattern already carries the weight. -->

### Example 1 — <SCENARIO>

```<lang>
<END-TO-END EXAMPLE INCLUDING A FAILURE PATH>
```

---

## Quick reference                                                     <!-- [CORE] §3.9 -->

<!-- Phrase tasks as the INTENT AN AGENT ARRIVES WITH ("Handle upstream
     errors"), not as API names. The How column is a copyable fragment.
     This is the section most likely to be read alone — it must stand without
     the prose above it. -->

| Task | How |
|------|-----|
| <Intent> | `<copyable fragment>` |
| <Intent> | `<copyable fragment>` |

---

## Sub-area guides                                    <!-- REQUIRED IF CHILDREN EXIST, §3.10 -->

<!-- Verify these paths resolve — relative links drift silently during
     restructuring and a dead child link is invisible to a human reader but
     fatal to an agent. Add a link check to CI. -->

Read the relevant guide alongside this file before writing <area> code.

| Area | Guide | <Install extra> |
|------|-------|-----------------|
| <Area> | [<path>/AGENTIC_USE.md](<path>/AGENTIC_USE.md) | `<extra>` |

---

*Generated for agent use. Covers <UNIT> <VERSION>.*
