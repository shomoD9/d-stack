# Changelog

User-visible changes are recorded here. Versions follow Semantic Versioning.

## [Unreleased]

## [1.1.0] - 2026-11-30

### Added

- Bundled `domain-modeling`, copied unchanged from Matt Pocock's mattpocock/skills (commit 9d775f4). `grill-with-docs` and `wayfinder` call it; the shell installer now includes it with those selections, and the missing-dependency notice is gone.
- Added the model-invocable `operator` skill for delegating work to Claude Code and Codex, monitoring jobs, verifying artifacts, and reporting results.
- Added the model-invocable `simplify-design` skill for cutting taglines, helper text, and secondary labels and simplifying purpose, architecture, design, and implementation without breaking anything.
- Added the model-invocable `declauding` skill, vendored unchanged at v0.13.0 from Oskar Austegard's oaustegard/claude-skills. It rewrites the prose tics of language models into plain human technical prose, as a clean rewrite or an annotated HTML diff.
- Updated the sixteen-skill catalog, usage examples, and plugin descriptions. The installer and plugin catalogs discover the new skill from the existing skills directory.

## [1.0.1] - 2026-10-16

### Fixed

- Added a 1024×1024 EB Garamond monogram icon for Claude and Codex listings.
- Put Claude and Codex marketplace installation first and replaced streamed shell examples with download-then-run instructions.
- Cleaned up credential-adjacent environment wording in build notes.
- Clarified the d-stack display name and Shomo publisher repository links.

## [1.0.0] - 2026-10-16

### Added

- Claude Code plugin manifest and d-stack marketplace for all twelve skills.
- Codex plugin manifest and marketplace alongside the current personal skills install path.
- HOME-respecting Bash installer with tool selection, single-skill selection, internal dependencies, update, uninstall, ownership checks, and bundled license notices.
- Generated skill catalog, install and usage guides, contribution guidance, issue and pull request templates.
- Frontmatter and manifest linting, installer lifecycle checks, Claude validation, and container-based CI.
- Build evidence and researched marketplace submission instructions.

### Changed

- Clarified one phrase in the original writing skill; behavior is unchanged.
- Preserved upstream credits, MIT notices, and the documented external dependency of `grill-with-docs`.

[1.1.0]: https://github.com/shomoD9/d-stack/releases/tag/v1.1.0
[1.0.1]: https://github.com/shomoD9/d-stack/releases/tag/v1.0.1
[1.0.0]: https://github.com/shomoD9/d-stack/releases/tag/v1.0.0
