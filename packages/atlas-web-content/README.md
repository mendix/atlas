# Atlas Web Content module automation

This is the package being used to automate the release of Atlas Web Content module.

Atlas Web Content owns the styling its building blocks, page templates and snippets need, including the Bootstrap
alert rules its markup uses. It styles on Atlas Core's semantic tokens (`--mx-*`) and its own component tokens
(`--alert-*`, `--header-*`, `--wizard-*`, defined in `web/_tokens.scss`). It does not need Atlas Legacy and reads no
Sass of another module. With Atlas Legacy installed, the building blocks keep the Atlas 4 look.

## Changelog

Changes in the module should be present in the `CHANGELOG.md` file.
