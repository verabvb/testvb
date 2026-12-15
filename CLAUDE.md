# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

A minimal static website made of standalone HTML pages (`index.html`, `about.html`, `catalog.html`, `product.html`, `help.html`, `faq.html`) in the repo root. There is no build system, package manager, CSS, JavaScript, or test suite. Pages do not yet link to each other or share any assets.

## Architecture

- No build/lint/test commands exist. To preview, open an `.html` file directly in a browser.
- Each page follows the same boilerplate (`<!DOCTYPE html>`, `lang="en"`, UTF-8 charset, viewport meta, `<title>`). Keep new pages consistent with it.
- `.gitignore` already anticipates future Node tooling (`node_modules/`, `dist/`, `build/`) and excludes `.env*` and `.claude/settings.local.json`. Its comments are in German.

## Conventions

Changes go on `feature/<name>` branches and are merged into `main` via GitHub pull requests (remote: `verabvb/testvb`). Don't commit directly to `main`.
