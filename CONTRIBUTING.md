# Contributing

Thanks for your interest in improving this preset. The goal is to keep it
tiny, focused, and a reliable drop-in replacement for two Spec Kit commands on
OpenCode.

## Scope

This preset only overrides:

- `commands/speckit.clarify.md`
- `commands/speckit.checklist.md`

Changes that expand scope (new commands, template overrides, core patches) are
generally out of scope here — open an issue first to discuss whether a
separate preset would be a better home.

## Development loop

1. Clone the repo and make your changes.

2. Create a throwaway Spec Kit project with the OpenCode integration:

   ```bash
   mkdir /tmp/opencode-ask-questions-test
   cd /tmp/opencode-ask-questions-test
   git init
   specify init . --here --integration opencode --script py \
     --ignore-agent-tools --non-interactive --force
   ```

3. Install the preset in development mode:

   ```bash
   specify preset add --dev /path/to/spec-kit-preset-opencode-ask-questions
   ```

4. Open the project in OpenCode and exercise the affected commands:

   - `/speckit.clarify` — run it on a feature spec with intentional
     ambiguity. Confirm the `question` picker appears, the recommendation is
     surfaced first, the recommended option is labelled `(Recommended)`,
     free-form input works, and answers integrate back into `spec.md`.
   - `/speckit.checklist` — confirm the initial questions are batched in one
     picker, options show candidate + why-it-matters text, the recommendation
     is first, and the checklist is generated or appended correctly.
   - Fallback — temporarily deny the `question` tool in OpenCode, or use a
     client that cannot render interactive forms, and confirm the commands
     fall back to the Markdown table and still complete.

5. Remove the dev install when done:

   ```bash
   specify preset remove opencode-ask-questions
   ```

Always test against a throwaway project, never a real project.

## Guidelines

- **Preserve upstream semantics.** The question flow, 5-question cap,
  taxonomy, extension hooks, constitution loading, and spec integration rules
  come from upstream Spec Kit. Only the rendering layer is this preset's
  concern.
- **Keep the recommendation contract.** Every multi-choice question should
  surface a single recommended option with one or two sentences of reasoning,
  and every short-answer question should include a suggested answer with
  reasoning.
- **Use the native free-form input.** Do not add a `Short`, `Custom`, or
  `Other` option to the picker: OpenCode always provides a free-form answer.
- **Keep headers short.** `header` is a topic label, maximum 30 characters.
  The full question belongs in `question`.
- **One question per call in `clarify`.** Batch only independent questions in
  `checklist`.
- **No new dependencies.** The preset must stay as two Markdown files plus
  `preset.yml`.
- **Match Spec Kit conventions.** When upstream changes the command
  structure (new sections, new hooks), rebase the overrides on the current
  `core_pack` commands and keep only the picker changes.

## Pull requests

- One concern per PR.
- Include a short description of what you tested and how.
- If the change affects user-visible behavior, update `README.md` and
  `CHANGELOG.md` in the same PR.
- Do not open a PR against the upstream Claude preset from this fork; it
  targets Claude Code, not OpenCode.

## Releasing (maintainers)

1. Bump `version` in `preset.yml`.
2. Add a new section to `CHANGELOG.md`.
3. Commit, tag, and push:

   ```bash
   git commit -am "release: vX.Y.Z"
   git tag -s vX.Y.Z -m "release: vX.Y.Z"
   git push origin main vX.Y.Z
   gh release create vX.Y.Z --generate-notes
   ```

   `tag.gpgSign=true` makes annotated tags signed by default. Always pass
   `-m`: without a message Git opens an editor, which hangs in non-interactive
   agent sessions. `-s` makes the signing intent explicit.

4. Note that the fork already contains upstream's `v1.0.0` tag. Start fork
   releases at `v2.0.0` and never reuse an upstream tag.
