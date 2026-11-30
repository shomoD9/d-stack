# d-stack

[![CI](https://github.com/shomoD9/d-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/shomoD9/d-stack/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/shomoD9/d-stack)](https://github.com/shomoD9/d-stack/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Skills for sharper questions, primary-source research, learning, clear writing, and delegated tool work in Claude Code and Codex.**

Sixteen workflows, plain Markdown, and supporting resources. Install the whole stack or choose a skill.

## Install

| Tool | Recommended path | Alternative |
| --- | --- | --- |
| Claude Code | Plugin marketplace commands below | Shell installer into `~/.claude/skills` |
| Codex | Plugin marketplace commands below | Shell installer into `~/.agents/skills` |
| Both | Shell installer with `--all` | Vercel's `skills` CLI |

In Claude Code:

```text
/plugin marketplace add shomoD9/d-stack
/plugin install d-stack@d-stack
```

### Codex marketplace

Current [Codex skill docs](https://developers.openai.com/codex/skills) use `~/.agents/skills` for personal skills. Older setups may use `~/.codex/skills`; this installer targets the current documented directory.

The repository also ships the [documented Codex plugin format](https://developers.openai.com/plugins/build/plugins):

```sh
codex plugin marketplace add shomoD9/d-stack
codex plugin marketplace list
```

With Codex CLI 0.162.1 or later, you can also install directly:

```sh
codex plugin add d-stack@d-stack
```

Catalog registration and CLI installation are tested. The [packaging guide](https://developers.openai.com/plugins/build/plugins) also describes desktop installation: restart the ChatGPT desktop app, open the Plugins Directory in Codex, choose **d-stack**, and install. Desktop discovery and activation need a desktop session and are not verified here. The standalone shell path works without that step.

### Shell installer

Or use the shell installer (Bash and Git required):

```sh
curl -fsSLO https://raw.githubusercontent.com/shomoD9/d-stack/main/install.sh
bash install.sh
# Choose a tool:
bash install.sh --claude
bash install.sh --codex
bash install.sh --all
# One skill, including any bundled dependencies:
bash install.sh --codex --skill research
```

To inspect the script before running it, download `install.sh`, read it, then run `bash install.sh --all`. Downloaded installs fetch `main`; set `D_STACK_REF=v1.0.1` on the Bash process to pin a release:

```sh
curl -fsSLO https://raw.githubusercontent.com/shomoD9/d-stack/v1.0.1/install.sh
D_STACK_REF=v1.0.1 bash install.sh --all
```

The installer respects `HOME`, preserves unowned skill directories, and includes license notices and supporting files. Repeating a command refreshes the same selection. Edits inside installer-owned skill folders are replaced on update and removed on uninstall; keep custom skills in separate folders. Use one install method per tool to avoid duplicate skills.

```sh
# From a local checkout or after downloading the installer:
bash install.sh --all --update
bash install.sh --codex --skill research --update
bash install.sh --all --uninstall
bash install.sh --claude --skill research --uninstall
```

Uninstall needs no network and only removes folders carrying this installer's ownership marker. Removing a single skill leaves shared dependencies in place. Plugin installs use the host's update/uninstall commands instead:

```text
/plugin marketplace update d-stack
/plugin update d-stack@d-stack
/plugin uninstall d-stack@d-stack
```

### With npx

Use the independently maintained [Vercel skills CLI](https://github.com/vercel-labs/skills) (Node.js 22.20+ and npm required):

```sh
npx skills add shomoD9/d-stack --global --agent claude-code codex --skill '*' --yes
# Select a skill explicitly:
npx skills add shomoD9/d-stack --global --agent codex --skill research --yes
```

The CLI manages its own links and metadata. Use its `remove` and `update` commands for that installation. Single-skill selection through this CLI does not resolve d-stack's internal dependencies; include `--skill grilling` (and `--skill domain-modeling` for `grill-with-docs` and `wayfinder`) for the workflows listed below.

## Usage

Start a new agent session after installing. Claude plugin skills use the `d-stack:` namespace; standalone Claude skills use their folder name. Codex skills can be selected with `$` or its skills picker.

| Goal | Claude plugin example | Codex example |
| --- | --- | --- |
| Investigate a question | `/d-stack:research Compare the primary sources for this design.` | `$research Compare the primary sources for this design.` |
| Stress-test a plan | `/d-stack:grill-me Review this migration plan.` | `$grill-me Review this migration plan.` |
| Learn a topic | `/d-stack:teach Explain database indexes through exercises.` | `$teach Explain database indexes through exercises.` |
| Delegate multi-step work | `/d-stack:operator Implement and verify this change through a coding agent.` | `$operator Implement and verify this change through a coding agent.` |
| Deepen a task | Give a task, then `/d-stack:be-depth-ambitious` | Give a task, then select `$be-depth-ambitious` |

The `operator` workflow requires an authenticated Claude Code or Codex CLI and the tools needed for its delegated task.

Skills may assume host-specific tools. In Codex, treat Claude's `Skill` calls as requests to load the named skill, and use an available interactive question tool when requested. Tool availability and workflow quality depend on the host; file installation alone does not verify every conversational workflow.

## Skill catalog

Generated from `skills/*/SKILL.md` frontmatter by `python3 scripts/lint.py --write-catalog`.

<!-- skills:start -->

| Skill | When to use it |
| --- | --- |
| [be-altitude-ambitious](skills/be-altitude-ambitious) | Invoked as /be-altitude-ambitious AFTER the user has already given the agent a task; it applies to the task just prompted. Rewrites that task to be higher, not bigger, by asking what goal sits behind it and what the owner of that outcome would do. |
| [be-depth-ambitious](skills/be-depth-ambitious) | Invoked as /be-depth-ambitious AFTER the user has already given the agent a task; it applies to the task just prompted. Rewrites that task to be deeper, not bigger, by asking what a top professional would do, starting from raw material, with specific methods and independent verification. |
| [be-range-ambitious](skills/be-range-ambitious) | Invoked as /be-range-ambitious AFTER the user has already given the agent a task; it applies to the task just prompted. Rewrites that task to be wider, not bigger, by bringing in specialists from other fields, including one who attacks the result. |
| [declauding](skills/declauding) | Load at the start of any task whose deliverable is prose another person will read — a PR description, commit message, README, doc, postmortem, blog post, issue or review comment, report, release note or essay — before drafting it, whether the result is pushed, posted, published or saved to a file, without being asked. Draft, then run this pass on the draft before handing it over. Also use when someone says "de-claude", "de-slop", "humanize this", "this reads like AI", "make it sound human", or asks for a voice, tone or register edit. Rewrites the constructions that mark prose as model-written (staged reveals, verdict headers, aphoristic closers, "it's not X, it's Y", em-dash drama, forced triads, flat-certainty adverbs, noun stacks, dropped 'that') into plain technical prose and checks the rewrite kept every claim. Not for fiction, poetry, code, or quoted text; for a full adversarial review of a deliverable use challenging. |
| [domain-modeling](skills/domain-modeling) | Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or editing a GLOSSARY.md, or recording or editing an ADR. |
| [grill-me](skills/grill-me) | A relentless interview to sharpen a plan or design. |
| [grill-with-docs](skills/grill-with-docs) | A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go. |
| [grilling](skills/grilling) | Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases. |
| [loop-me](skills/loop-me) | Grill me about specs for the workflows I want to build, within this workspace. |
| [need-reading-material](skills/need-reading-material) | The user is in need for inspiration. Find them high quality sources to read. |
| [operator](skills/operator) | Operate Claude Code and Codex as services when acting as an orchestrator or chat assistant. Load before starting work to choose direct action or delegation, write a self-contained prompt, monitor the job, verify its output, and report the result. |
| [research](skills/research) | Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated to a background agent. |
| [simplify-design](skills/simplify-design) | Simplify a product, screen, or codebase toward the standard of Linear's website or Apple Notes. Use when designing, reviewing, or refactoring UI, architecture, or implementation and the goal is fewer elements, labels, and moving parts without breaking anything. |
| [teach](skills/teach) | Teach the user a new skill or concept, within this workspace. |
| [wayfinder](skills/wayfinder) | Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on your issue tracker, and resolve them one at a time until the way to the destination is clear. |
| [write-without-ai-slop](skills/write-without-ai-slop) | Draft original expository and analytical prose that is clear, neutral, specific, human, and free of generic AI-writing patterns. Use when writing a new essay, article, post, newsletter, speech, script, memo, guide, syllabus, research summary, literature review, explanation, or argument from a prompt, brief, outline, notes, facts, or source material rather than editing an existing draft. |

<!-- skills:end -->

`grill-me`, `grill-with-docs`, `wayfinder`, and `loop-me` invoke `grilling`. `grill-with-docs` and `wayfinder` also invoke `domain-modeling`. The shell installer includes these automatically for those selections.

## Development

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r scripts/requirements.txt
python3 scripts/lint.py
bash scripts/test-install.sh
claude plugin validate . --strict
claude plugin validate .claude-plugin/plugin.json --strict
```

See [CONTRIBUTING.md](CONTRIBUTING.md), [CHANGELOG.md](CHANGELOG.md), [build evidence](docs/BUILD-NOTES.md), and [marketplace submission instructions](docs/MARKETPLACE-SUBMISSION.md).

## Credit

Most of the grilling and planning skills come from Matt Pocock's [mattpocock/skills](https://github.com/mattpocock/skills), released under the MIT License.

- `grill-me`, `grill-with-docs`, `domain-modeling`, `wayfinder`, `research` and `teach` are copied from that repository without changes.
- `grilling` is an edited version of the upstream skill. `loop-me` is derived from it.

`declauding` comes from Oskar Austegard's [oaustegard/claude-skills](https://github.com/oaustegard/claude-skills), released under the MIT License. It is copied from the [declauding-v0.13.0 release](https://github.com/oaustegard/claude-skills/releases/tag/declauding-v0.13.0) without changes.

`need-reading-material` and `write-without-ai-slop` are Shomo's own. `be-depth-ambitious`, `be-altitude-ambitious` and `be-range-ambitious` are inspired by Felix Rieseberg's essay [How to be more ambitious: a tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/).

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the upstream copyright notices and license texts.

## License

[MIT](LICENSE) for Shomo's own work. Upstream material keeps its own copyright notice, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
