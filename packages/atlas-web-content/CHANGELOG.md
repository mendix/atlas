# Changelog

All notable changes to this widget will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Breaking changes

-   Atlas Web Content now styles on Atlas Core's semantic tokens (`--mx-*`). It needs an Atlas Core version that defines them.

### Changed

-   The building blocks, page templates and snippets own their styling and no longer need Bootstrap or Atlas Legacy. Atlas Web Content adopts the parts of Bootstrap's alert that its markup uses (bottom margin, heading and paragraph margins). With Atlas Legacy installed, Bootstrap's rules still win, so the Atlas 4 look stays.
-   The alert, hero header and wizard variables (`--alert-*`, `--header-*`, `--wizard-*`) are now defined by Atlas Web Content, with defaults on the semantic tokens. A theme that sets them keeps working.
-   Fixed colors read tokens now: the master-detail background and the status page icon follow `--mx-color-surface` and `--mx-color-text-inverse`, the chat load-more button `--mx-color-on-primary`. The chat's phone spacing (`--m-spacing-large`) became `--mx-space-md`. The values are the same in the default theme.
-   `alert-info` is styled like `alert-primary`, as it was through the `.alert` rule.

## [4.4.0] Atlas Web Content - 2026-9-29

### Changed

-   We updated widgets versions.

## [4.3.0] Atlas Web Content - 2026-2-23

### Changed

-   We remove Maps widget from the module due to dependencies license issues. Maps widget will be restored once the new development completed.

## [4.2.0] Atlas Web Content - 2025-10-13

### Breaking changes

-   Design properties from data widgets 3.5.0 and above is needed for page template and building blocks using galleries to work.

### Changed

-   We updated page some page templates.
-   Lists templates renamed into Galleries / Lists to reflect update on modern client support gallery widget usage.
-   Galleries / Lists templates are updated to have card view sample and more filters.

### Added

-   We added new building blocks based on container and layout configs.
-   We added new and updated building blocks and templates based on new Gallery configurations.

## [4.1.0] Atlas Web Content - 2025-8-18

### Changed

-   We removed select entity page templates that still uses dojo core widget (template grid).

## [4.0.0] Atlas Web Content - 2025-5-8

### Breaking change

-   Atlas major changes. Atlas 4 will fully utilize css variables instead of SASS variables.

## [3.8.0] Atlas Web Content - 2025-4-16

### Changed

-   We updated studio pro minimum version to 10.21 to support Mendix 11.

## [3.7.0] Atlas Web Content - 2024-11-14

### Changed

-   We update Pageheader_WithSearch building block to use combobox instead of Dropdown to support modern client.
-   We updated Atlas Web Content minimum version to SP 10.12.6.

## [3.6.0] Atlas Web Content - 2024-6-11

### Changed

-   We update the login page to support modern client, Validation Message widget is no longer being used to display login error in favor of using entity LoginContext.

## [3.5.1] Atlas Web Content - 2024-1-18

### Fixed

-   We fixed missing widgets in the module.

## [3.5.0] Atlas Web Content - 2023-12-21

### Breaking changes

-   Minimum required version of Studio Pro is set to v10.6.0.

## [3.4.1] Atlas Web Content - 2023-12-7

### Changed

-   We update template pages to support modern client.

## [3.4.0] Atlas Web Content - 2023-5-17

### Breaking changes

-   Minimum required version of Studio Pro is set to v9.24.0.

## [3.3.0] Atlas Web Content - 2023-3-15

### Changed

-   Minimal required version of Studio Pro is v9.18.4 and above.

## [3.2.0] Atlas Web Content - 2022-11-29

### Added

-   We added HTMLElement widget.

## [3.1.2] Atlas Web Content - 2022-11-1

### Changed

-   We updated all widgets.

## [3.1.1] Atlas Web Content - 2022-4-1

### Fixed

-   We fixed this module to be compatible with strict CSP mode.

## [3.1.0] Atlas Web Content - 2022-2-25

### Added

-   Added support for setting variables using relative length CSS units.

## [3.0.6] - 2021-09-28

### Changed

-   We updated all widgets
-   We changed building blocks to contain new Image widget

## [3.0.5] - 2021-08-03

### Changed

-   Changed the Building blocks documentation URLs to Atlas 3

## [3.0.4] - 2021-07-27

### Changed

-   We fixed a style issue in Wizard's building blocks.

## [3.0.3] - 2021-06-29

### Changed

-   We defined the module as UI Resource.
