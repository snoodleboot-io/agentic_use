<!-- Example: DSL variant. See ../README.md §5 for the specification. -->

# Example — DSL variant

When the unit's "API" is a **language the agent emits** rather than a library it
calls, the skeleton changes shape (§5). The two things that make this variant
work are both visible below: the vocabulary is declared **closed**, and the
**output contract** is stated before anything else.

This example is illustrative — `routeplan` is not a real tool.

---

# AGENTIC_USE.md — authoring routeplan (`.route`) for agents

You author **routeplan** rule files (`.route`). Given a description of how
traffic should reach a set of services, emit a `.route` that implements it.

**Output rules:** emit **only** valid routeplan (this manual is the complete
grammar — do not invent keywords). Prefer fewer, correct rules over many
guessed ones. Every output must parse.

---

## 1. Document structure

A `.route` document has:

- **exactly one** `upstreams { … }` block (the backends — the source of truth),
- **one or more** `route <name> { … }` blocks (the matching rules),
- **zero or one** `defaults { … }` block.

Comments are `# to end of line`. Blocks may appear in any order. Routes are
evaluated **top to bottom; the first match wins** — so order is semantic, not
cosmetic.

Minimal valid document:

```route
upstreams {
  api = "http://api:8080"
}
route all {
  match path = "/*"
  to api
}
```

---

## 2. Vocabulary

This is the complete list. Nothing outside it is valid.

### Upstream entries

`<id> = "<url>"`. `<id>` starts with a letter, then letters/digits/`_` (max 64).
URL must be quoted and carry an explicit scheme and port.

### Route fields

| field | syntax | notes |
|---|---|---|
| `match` | `match path = "/api/*"` | required; one per route. Also `host`, `method`. |
| `to` | `to api` | required; must name an upstream declared above |
| `weight` | `weight = 80` | integer 1–100; only meaningful with multiple `to` lines |
| `timeout` | `timeout = 30s` | duration literal: `s` or `ms` only |
| `retry` | `retry = 3` | integer 0–5 |

### Duration literals

`30s`, `500ms`. No other units. Bare integers are **not** durations.

---

## 3. Minimal valid document

See §1. A realistic two-route file:

```route
upstreams {
  api    = "http://api:8080"
  static = "http://cdn:80"
}

route assets {
  match path = "/static/*"
  to static
  timeout = 5s
}

route default {
  match path = "/*"
  to api
  timeout = 30s
  retry = 2
}
```

The specific rule precedes the catch-all — reversed, `assets` would be
unreachable.

---

## 4. Authoring method

1. Extract the upstreams from the description; declare each once.
2. Order routes **most specific first**. A `/*` match anywhere but last makes
   everything below it dead.
3. Set `timeout` per route from its expected latency, not globally — a static
   asset route and a report-generation route do not share a sensible timeout.
4. Add `retry` only for **idempotent** paths. Retrying a POST duplicates writes.

---

## 5. Hard constraints (do NOT violate)

- Emit only the vocabulary in §2. No invented keywords or fields.
- Every `to` must name an upstream declared in the `upstreams` block; a
  dangling reference is a parse error, not a warning.
- Durations carry `s` or `ms`. `timeout = 30` fails to parse.
- Exactly one `upstreams` block; at least one route.
- Weights across a route's `to` lines must sum to 100.
- Output must parse as routeplan.

---

## 6. Cheat-sheet

```
upstreams { <id> = "<scheme>://<host>:<port>" ... }
route <name> {
  match path|host|method = "<pattern>"     # required, one per route
  to <upstream-id>                         # required, repeatable with weight
  weight = 1..100   timeout = <n>s|<n>ms   retry = 0..5
}
defaults { timeout = <dur>  retry = <n> }
# comment to end of line
```
