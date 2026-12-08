# OpenCode Ask Questions Preset

[![License: MIT](https://flat.badgen.net/github/license/sdpilon/spec-kit-preset-opencode-ask-questions)](LICENSE)
[![Spec Kit](https://flat.badgen.net/badge/SpecKit/1.4.8%2B/blue)](https://github.com/github/spec-kit)
[![OpenCode](https://flat.badgen.net/badge/OpenCode/compatible/5A3FFF?icon=opencode)](https://opencode.ai)

> A [Spec Kit](https://github.com/github/spec-kit) preset that replaces the Markdown-table question rendering in `/speckit.clarify` and `/speckit.checklist` with [OpenCode's](https://opencode.ai) native `question` picker — with a recommended option and reasoning on every prompt.

This is a fork of [rafagomes/spec-kit-preset-claude-ask-questions](https://github.com/rafagomes/spec-kit-preset-claude-ask-questions) by 0xrafasec, adapted for OpenCode and rebased on the Spec Kit 1.4.8 commands. The upstream preset targets Claude Code's `AskUserQuestion`; use that preset if you are on Claude Code.

---

## Why

Spec Kit's default `clarify` and `checklist` commands surface multiple-choice questions as Markdown tables. You read the table and type back a row letter.

OpenCode has a native UI for exactly this: the `question` tool. It renders an interactive picker, enforces one-of-N selection, and always offers a free-form answer.

This preset swaps the table rendering for that picker — and bakes in an **always-on recommendation**: the agent puts the most suitable option first and explains why in that option's description, so you can accept it in one click or deliberately override it.

### Before

```
| Option | Description                                   |
| ------ | --------------------------------------------- |
| A      | Reject duplicates with an error               |
| B      | Merge duplicates silently                     |
| C      | Prompt the user on conflict                   |
| Short  | Provide a different short answer (≤5 words)   |

Please reply with A, B, C, or Short.
```

### After

An OpenCode picker with:

- **Question first:** the picker shows the full question, followed by a plain-language `Why it matters` line.
- **Recommendation explained:** the recommended option is first, labelled `(Recommended)`, with a sentence or two of reasoning in its description.
- Each option rendered as a selectable row; OpenCode numbers the options, so labels have no `A.`/`B.`/`C.` prefixes.
- A free-form answer field, always available without an extra "Short"/"Custom" option.
- One click → answered → integrated back into the spec or used to build the checklist.

---

## What it changes

| Command | Behavior |
| --- | --- |
| `/speckit.clarify` | Asks up to 5 clarification questions, one at a time, with a pre-computed recommendation and reasoning. Uses the `question` picker. |
| `/speckit.checklist` | Asks the initial contextual questions in one batched picker (up to 3), then up to 2 follow-ups. Uses the `question` picker for the Option / Candidate / Why-It-Matters selection. |

**Untouched:** every other Spec Kit template and command. This preset is scoped to the two commands above and has no effect on `specify`, `plan`, `tasks`, `implement`, `analyze`, or any template file.

Because the overrides are rebased on Spec Kit 1.4.8, they keep the current behavior that older copies of this preset predate: extension hook execution, constitution loading, question-writing quality rules, and the checklist ownership / `TEMPLATE_CONTENT` flow.

---

## Requirements

- [Spec Kit](https://github.com/github/spec-kit) `>= 1.4.8`
- [OpenCode](https://opencode.ai) with the built-in `question` tool available (it is on by default). The client must support interactive forms.
- If `question` is unavailable, denied by permissions, or cancelled, the commands fall back to their Markdown-table rendering so the workflow still completes.

Not for Claude Code. Use [the upstream preset](https://github.com/rafagomes/spec-kit-preset-claude-ask-questions) there.

---

## Installation

### From a tagged release (recommended)

```bash
specify preset add --from https://github.com/sdpilon/spec-kit-preset-opencode-ask-questions/archive/refs/tags/v2.0.2.zip
```

### From a local clone (for development)

```bash
git clone https://github.com/sdpilon/spec-kit-preset-opencode-ask-questions
specify preset add --dev ./spec-kit-preset-opencode-ask-questions
```

### Verify

```bash
specify preset list
specify preset info opencode-ask-questions
ls .opencode/commands/speckit.clarify.md .opencode/commands/speckit.checklist.md
```

### Remove

```bash
specify preset remove opencode-ask-questions
```

---

## How it works

Spec Kit resolves command files from installed presets before writing them to the agent's command directory (`.opencode/commands/` for OpenCode). This preset ships two command overrides:

```
commands/
├── speckit.clarify.md       # replaces speckit.clarify
└── speckit.checklist.md     # replaces speckit.checklist
```

Each override is a drop-in replacement for the upstream command, with the question presentation rewritten to call OpenCode's `question` tool:

```json
{
  "questions": [{
    "question": "<question>\n\nWhy it matters: <one sentence>",
    "header": "<short topic label>",
    "options": [
      {"label": "<recommended option> (Recommended)", "description": "<longer reasoning>"},
      {"label": "<other option>", "description": "<description>"}
    ],
    "multiple": false
  }]
}
```

The rest of the command logic — the ambiguity taxonomy, the 5-question cap, the spec integration rules, and the checklist generation rules — is preserved from Spec Kit 1.4.8, so the preset is a **presentation-layer change**.

No Python hooks, no core patches, no extension registration. The preset is file-for-file compatible with the Spec Kit preset catalog format.

### Picker details

- The question text leads, followed by a `Why it matters:` line.
- The recommended option is always first and its label ends with ` (Recommended)`; its description carries the recommendation reasoning.
- `header` is a short topic label, never the full question.
- Picker labels omit letter prefixes; OpenCode numbers the options. The fallback Markdown table keeps letters so users can reply with a letter.
- Free-form input is automatic. The preset does **not** add a `Short`, `Custom`, or `Other` option.
- `clarify` asks exactly one question per `question` call.
- `checklist` batches independent initial questions into one call (up to 3) and follow-ups into a second call (up to 2).
- If the picker is unavailable, denied, or dismissed, the command falls back to the original table (or treats a dismissal as a skipped question).

---

## Compatibility

- ✅ **Stacks cleanly** with template-only presets (e.g. `lean`, `toc-navigation`).
- ⚠️ **Conflicts** with any other preset that also overrides `speckit.clarify` or `speckit.checklist`. Only the last preset applied wins for a given command.
- ❌ **Not useful** for Claude Code, Copilot, Gemini, Codex, or other agents without OpenCode's `question` tool. The fallback table works, but you lose the picker.
- ⚠️ **Spec Kit 1.4.8+**: the command bodies are rebased on that release. A later Spec Kit release may change the core command flow; rebase the overrides when that happens.

---

## Versioning

This preset follows [Semantic Versioning](https://semver.org/):

- **MAJOR** — breaking change to the command contract or target agent.
- **MINOR** — additive change (new optional behavior, new command override).
- **PATCH** — wording tweaks, typo fixes, doc updates.

The fork starts at **2.0.0** because it changes the target agent, replaces the Claude-specific rendering, and rebases the commands on Spec Kit 1.4.8. Upstream's 1.0.0 history is preserved in [CHANGELOG.md](CHANGELOG.md).

See [CHANGELOG.md](CHANGELOG.md) for release history.

---

## Contributing

Issues and PRs are welcome on this fork. See [CONTRIBUTING.md](CONTRIBUTING.md) for the development loop, testing workflow, and release process.

---

## License

[MIT](LICENSE) © 2026 0xrafasec (upstream) and sdpilon (OpenCode fork).

Spec Kit is a project of GitHub, Inc., licensed under MIT. This preset is an independent community contribution and is not officially affiliated with or endorsed by GitHub or OpenCode.
