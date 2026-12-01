The `openspec-corpus` plugin: documents what an existing app does today as an OpenSpec corpus, one capability spec at a time. The corpus is grounding for a redesign or a newcomer; nothing in it is a proposal.

> Written from `SKILL.md`, `marketplace.json` and the #39 live test on 2026-12-01.

## Where it lives

* `plugins/openspec-corpus/skills/openspec-corpus/SKILL.md`: the whole skill. No reference files, no scripts.
* Writes, in the target repo, `openspec/specs/<capability>/spec.md`.

## What it does

* **`/openspec-corpus:openspec-corpus outline`** charts the outline: splits the app into capabilities by behaviour (never by module or command), gives the domain model and each integration axis a capability of its own, lists requirement titles under each, marks the core loop to draft first and names what is left out. It stops for the user's approval and saves the outline wherever the user says (a ticket, or a file on a throwaway branch), never in `openspec/specs/`.
* **`/openspec-corpus:openspec-corpus <capability>`** drafts one capability per session: reads the docs and the code, records a **Flag** where they disagree and a **Known gap** where the app falls short and an open ticket covers it, then validates and stops for review.

## How it works

* **User-invoked only**: `disable-model-invocation: true`, with `argument-hint: "outline | <capability name>"`.
* **Pinned validator**: `npx -y @fission-ai/openspec@2.2.0 validate <capability> --type spec --strict --no-interactive`. OpenSpec 2.2.0 was confirmed to carry all three flags.
* **Writing rules**: requirements state boundary behaviour, not mechanics; backend differences are `Variant:` scenarios, not forks; behaviour owned by another capability is cited by name, never restated; every requirement body uses `SHALL`/`MUST` and stays under 500 characters.
* A known gap names its parent epic only where the tracker has epics.

## Gotchas

* **It assumes the app already behaves.** Charting a repo with no code yet leaves every requirement a known gap with no ticket; in the live test the skill stopped to ask what the corpus should describe rather than guessing.
* **It never runs `openspec init`**, which would install OpenSpec's own agent skills; the validator needs only `openspec/specs/`.
* **It never files tickets.** A shortfall with no open ticket is reported for the user to decide on.
* Packaged from a personal skill (#39); the personal copy was deleted so the skill loads once.
