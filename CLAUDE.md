# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a collection of command line tools for macOS, containing three bash scripts that provide system utilities:

- **clone-repo**: Clones GitHub repositories into an organized directory structure under `$GIT_ROOT`
- **kill-dock**: Restarts the macOS Dock
- **toggle-dock**: Toggles macOS Dock position between left and bottom

## Architecture

All tools are standalone bash scripts with no external dependencies beyond standard Unix utilities and git. Each script:
- Uses `#!/usr/bin/env bash` shebang
- Sets `set -eu` for strict error handling
- Is executable and designed to be added to PATH

### clone-repo Structure
- Requires `$GIT_ROOT` environment variable
- Parses both SSH (`git@host:owner/repo`) and HTTPS (`https://host/owner/repo`) URLs
- Creates organized directory structure: `$GIT_ROOT/HOST/OWNER/REPO`
- Handles `www` prefix removal and `.git` suffix stripping

## Development Notes

- No build process required - scripts are directly executable
- No test framework present
- Scripts follow defensive programming practices with input validation
- All tools are self-contained with clear usage patterns

## Environment Requirements

- macOS (for dock-related tools)
- `$GIT_ROOT` environment variable must be set for clone-repo
- git must be available in PATH for clone-repo