# Changelog

All notable changes to this skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-05-08

### Changed
- **Breaking**: Removed all HEP-specific guidance from the main `SKILL.md` to make
  the skill genuinely domain-agnostic. HEP-specific content (blinding protocols,
  analysis-note structure, dual ROOT+matplotlib plotting) is no longer in the
  pipeline; skills produced for HEP projects should add this themselves.
- Merged former Phase 0 (Establish Access) into Phase 1 (Structural Survey)
  — the access step is preliminary, not a full phase.
- Tightened Phase 7 from 12 output sections to 8 generic ones.
- Removed the "Additional Domain-Specific Considerations" section
  (HEP-specific; superseded by domain-agnostic pipeline).
- Translated `templates/distilled-skill.md` from Chinese to English so it can
  be filled in by users worldwide.

### Added
- `README.md` — GitHub-facing entry point distinct from the agent-facing `SKILL.md`.
- `LICENSE` (MIT).
- `.gitignore`.
- `CHANGELOG.md` (this file).
- `See Also` section in `SKILL.md` linking to template and example.
- Disclaimer in `references/example-distillation.md` clarifying that the two
  output skills it references (`cepc-higgs-p8-analysis`,
  `ihep-hep-analysis-workflow`) are the author's private skills and not part
  of this public repository.

### Fixed
- `references/example-distillation.md` previously implied the referenced output
  skills lived alongside it; now it states they are private and shows only the
  distillation process and key extractions.

## [1.1.0] - 2026-05-06

Initial public-style version (Hermes-internal). HEP-specific guidance was
included inline. Single-language docs were inconsistent (English `SKILL.md`,
Chinese template / example).

[2.0.0]: https://github.com/xinzhuwang-wxz/scientific-codebase-distillation/releases/tag/v2.0.0
