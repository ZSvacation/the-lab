# The Lab

A collaborative project. We don't know what it is yet — that's the point.

## Getting Started

### First time setup (for your friend)

```bash
git clone https://github.com/ZSvacation/the-lab.git
cd the-lab
open index.html
```

### Before every work session

```bash
git pull origin main
git checkout -b my-feature-name
```

### When you're done

```bash
git add .
git commit -m "describe what you did"
git push origin my-feature-name
```

Then open a Pull Request on GitHub to merge into `main`.

## Using Claude Code

Both collaborators use Claude Code independently. Claude reads `CLAUDE.md` for project context, `BACKLOG.md` for current tasks, and `CHANGELOG.md` for recent history.

Just open Claude Code in the `the-lab` folder and start working.
