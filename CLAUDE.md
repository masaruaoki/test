# CLAUDE.md

This file provides context and guidance for AI assistants working in this repository.

## Project Overview

This is a minimal static HTML & CSS project created as part of [Progate](https://progate.com/), a Japanese online programming education platform. It was originally built as a beginner exercise to learn how to set up a local HTML/CSS development environment.

- **Language:** Japanese (UTF-8 content)
- **Tech stack:** Static HTML5 and CSS3 — no frameworks, no build tools, no dependencies
- **Purpose:** Learning/educational exercise

## Repository Structure

```
/
├── index.html          # Main page (Japanese: "Let's set up an HTML & CSS development environment!")
├── stylesheet.css      # Global stylesheet
└── MA_pic_twitter.jpeg # Image asset (480x480px JPEG)
```

## File Details

### `index.html`
- Standard HTML5 document with `<!DOCTYPE html>` declaration
- Charset: UTF-8 (required for Japanese content)
- Links to `stylesheet.css` via a `<link>` tag in `<head>`
- Single `<h1>` with class `title` and a `<p>` element in `<body>`

### `stylesheet.css`
- Single rule: `.title { color: #02ccba; }` (turquoise/cyan color)
- Class-based selectors are the convention

### `MA_pic_twitter.jpeg`
- 480x480 pixel JPEG image asset
- Do not modify or delete unless explicitly instructed

## Development Workflow

There is **no build step**. To view the project, open `index.html` directly in a browser.

### No tooling installed — do not assume:
- No package manager (npm, yarn, pip, etc.)
- No bundler (webpack, Vite, Parcel, etc.)
- No linter or formatter configs
- No test runner or test files
- No CI/CD configuration

## Code Conventions

- **HTML:** Standard HTML5 structure; use `class` attributes for styling hooks
- **CSS:** Class-based selectors; use hex color values (e.g., `#02ccba`)
- **Encoding:** Always use UTF-8 (essential for Japanese text)
- **Indentation:** 2-space indentation in HTML

## Git Workflow

- **Main branch:** `master`
- **Active working branch:** Claude-specific feature branches prefixed with `claude/`
- Commits should be clear and descriptive
- No `.gitignore` is present — avoid committing IDE/OS-specific files (e.g., `.DS_Store`, `.idea/`)

## Guidance for AI Assistants

- This is a **simple, minimal codebase**. Keep changes focused and proportional — do not introduce frameworks, build tools, or abstractions that go beyond the project's scope.
- Do not add dependencies unless explicitly requested.
- Do not create new files unless necessary; prefer editing existing ones.
- Respect the UTF-8 encoding and Japanese content.
- Do not add `.gitignore`, linters, or tooling configs unless the user asks.
