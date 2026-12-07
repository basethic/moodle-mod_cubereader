# CubeReader — interactive reading activity for Moodle

`mod_cubereader` is the activity module for the CubeReader interactive reading toolkit developed for Cube.bg. It depends on [`local_cubereader`](https://github.com/basethic/moodle-local_cubereader) build 2026101603 or later, which must be installed first.

**Community source preview — based on 0.5.0 alpha (build 2026101603).** The paired plugins passed a clean Moodle 4.5.17 and 5.3.2 PHPUnit integration matrix on PHP 8.3/PostgreSQL 17. This is experimental source, not a tagged production release or an approved Marketplace listing. Install on staging only; do not overwrite an existing CubeReader installation. See [source preview evidence and limits](SOURCE-PREVIEW.md).

## Features

- A native Moodle activity with teacher-provided English story text, optional cover and original narration.
- Click/tap words and phrases for contextual IPA, Bulgarian meanings, example sentences and optional pronunciation audio supplied by the local engine.
- Teacher review, saved words, practice and Moodle completion-on-view.
- Moodle File API, access capabilities and backup/restore implementations; scoped activity/privacy integration tests passed; the complete backup/restore round-trip and broader privacy review remain release gates.

## Installation and use

1. On a staging Moodle, install the shared engine under `local/cubereader` (see its README for configuration and own-provider requirements).
2. Install this repository under `mod/cubereader`, relative to the Moodle web root (under `public/` for the split layout where applicable). Complete notifications and purge caches.
3. In a course, add a CubeReader activity. Enter your own text, choose A1–B2, English→Bulgarian and British English, and optionally upload your own narration/cover. Newly created activities start hidden.
4. Prepare/review the cards with the engine, generate/import audio using your own compatible TTS instance, then test as a learner and publish manually.

The activity does not offer access to the private Cube.bg Moodle or TTS service. It does not generate or transcribe the whole narration automatically. No proprietary course content, user records or credentials are included.

## License and development

GNU GPL v3 or later (LICENSE). See the shared engine repository for the complete QA, privacy and publication checklist. Future paid services are outside the scope of this source review. Report issues with synthetic reproductions; see SECURITY.md.
