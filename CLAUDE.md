# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

gh2md is a Python CLI tool that exports GitHub repository issues and pull requests to markdown files. It uses the GitHub GraphQL API (v4) and supports both single-file and multiple-file output formats.

## Common Commands

| Command | Purpose |
|---------|---------|
| `make test` | Run full test suite via tox |
| `make lint` | Run code linting (black check + flake8) |
| `make format` | Auto-format code with black |
| `make build` | Build distribution (sdist + wheel) |
| `make install` | Install package in development mode |
| `pytest tests/test_gh2md.py -k test_name` | Run a single test |

Tests require `GITHUB_ACCESS_TOKEN` environment variable to be set.

## Architecture

### Entry Point
- Console entry point: `gh2md=gh2md.gh2md:main`
- Main function: `src/gh2md/gh2md.py:main()` (line 861)

### Core Data Structures (dataclasses in gh2md.py)
- **GithubComment** (line 56): Represents a comment on an issue/PR
- **GithubIssue** (line 70): Represents an issue or pull request
- **GithubRepo** (line 92): Root object representing a repository
- **GithubAPI** (line 177): Handles GitHub GraphQL API queries with pagination and retry logic

### Key Functions
| Function | Line | Purpose |
|----------|------|---------|
| `parse_args()` | 102 | Parse CLI arguments |
| `export_issues_to_markdown_file()` | 668 | Convert repo data to markdown files |
| `format_issue_to_markdown()` | 744 | Format single issue as markdown |
| `get_environment_token()` | 804 | Retrieve GitHub token from env/file |
| `get_environment_endpoint()` | 820 | Get GitHub API endpoint URL |

### Markdown Templates
- Located in `src/gh2md/templates_markdown.py`
- Separate module for maintainability

## Authentication

Token resolution priority:
1. `GITHUB_ACCESS_TOKEN` environment variable
2. `~/.config/gh2md/token` file
3. `~/.github-token` file

API endpoint can be overridden with `GITHUB_API_URL` for GitHub Enterprise.

## Output Formats

**Single file**: All issues/PRs in one markdown file, sorted by number (descending)

**Multiple files** (`--multiple-files`): One file per issue with naming convention:
- Default: `{created_at}.{number}.{type}.{state}.md`
- With `--idempotent-paths`: `issues/1.md`, `pull/2.md`

## Code Style

- Black for formatting
- Flake8 for linting (ignores: E501, E225, E226, E265, F403, E116, F405, W503)
