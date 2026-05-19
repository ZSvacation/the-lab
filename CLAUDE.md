# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

The Lab is a collaborative website/app built by two people (Zubin + friend). The project is intentionally open-ended — it could become anything. Start simple, evolve as needed.

## Tech Stack

Plain HTML, CSS, and JavaScript. No frameworks, no build tools, no package manager. Open `index.html` directly in a browser to run.

## File Structure

- `index.html` — main page, entry point
- `style.css` — all styles
- `script.js` — all JavaScript

As the project grows, add new pages/files as needed but keep things flat and simple until complexity demands otherwise.

## Collaboration Workflow

**Two people work on this repo from separate computers, each using their own Claude Code session.**

### How to stay in sync

1. **Always pull before starting work:** `git pull origin main`
2. **Work on a branch:** `git checkout -b your-feature-name`
3. **Push your branch and open a PR** — don't push directly to `main`
4. **After merging, both people pull main** to stay current

### Shared files to keep updated

- **BACKLOG.md** — Ideas, features, bugs, and tasks. Add items here. Mark things done when completed. Both collaborators and their Claude Code sessions should read this before starting work.
- **CHANGELOG.md** — After merging a PR, add a short entry describing what changed. This helps the other person (and their Claude) quickly understand recent changes without reading every commit.

### When using Claude Code

- Read BACKLOG.md at the start of a session to understand current priorities
- After finishing work, update BACKLOG.md (mark done) and CHANGELOG.md (add entry)
- Write clear commit messages — the other person's Claude will read them for context
- If you make an architectural decision (add a library, change structure, etc.), document it in this file under "Decisions"

## Decisions

Log important decisions here so both collaborators stay aligned:

- **2026-05-18:** Started with plain HTML/CSS/JS, no framework. Add one only when needed.
