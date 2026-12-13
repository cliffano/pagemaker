# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Changed
- Upgrade Bob to 5.5.1

## 1.6.0 - 2026-11-23
### Added
- Add CodeQL code scanning workflow and Code Scanning Status badge

### Changed
- Upgrade Ubuntu to 26.04
- Upgrade cliffano/studio to 4.0.0
- Restrict GitHub Actions workflows token permissions to contents read
- Switch release workflows runner to ubuntu-slim

## 1.5.0 - 2026-09-14
### Added
- Add update-examples capability.

### Changed
- Parameterise UPDATE_GH_ID

## 1.4.0 - 2026-09-02
### Added
- Support building optional templates

## 1.3.0 - 2026-08-02
### Added
- Add AGENTS.md to dotfiles list

## 1.2.0 - 2026-07-31
### Added
- Add MD029 to mdl lint exclusion

## 1.1.0 - 2026-07-30
### Added
- Add templates/index.md.jazz to dotfiles list
- Add AGENTS.md

### Changed
- Restructure Makefile to use MAKEITSO standard

## 1.0.0 - 2026-07-11
### Added
- Add run hook, deps extra, and set generator vars
- Add Markdown lint check
- Add README partials, update-partials target
- Add test for generated Markdown file
- Add deps-upgrade impl using pkjutil

### Changed
- Move example to project-site subfolder
- Standardise repo Makefile structure

## 0.10.0 - 2026-04-11
### Added
- Initial version
