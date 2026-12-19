# OSS Maintainer Kit

A lightweight toolkit for open-source maintainers to automate issue triage, PR checks, and release notes.

## Features
- Issue triage with suggested labels
- Pull request checklist validation
- Release notes generation from commit/PR titles

## Usage
```bash
python3 maintainer_kit.py triage --title "Fix crash on startup" --body "Steps to reproduce..."
python3 maintainer_kit.py pr-check --title "feat: add config loader" --body "Adds tests and docs"