# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

This is a **GitHub profile repository** (`RudraAcharya15/RudraAcharya15`). The primary file is `README.md`, which renders as the public-facing GitHub profile page for the user **RudraAcharya15**.

## Repository Structure

```
RudraAcharya15/
├── README.md       # GitHub profile page (rendered at github.com/RudraAcharya15)
└── CLAUDE.md       # This file
```

## Development Conventions

- **Primary artifact**: `README.md` — keep it concise, visually clean, and up to date.
- Use standard GitHub Flavored Markdown (GFM) for all `.md` files.
- Prefer badges, shields, and stats widgets that load from external services over static images where possible (e.g. `shields.io`, GitHub stats cards).
- Do not commit build artifacts, secrets, or credentials.

## Common Tasks

### Updating the profile README
Edit `README.md` directly. No build step is required — GitHub renders it automatically on push to the default branch.

### Commit style
Use short, descriptive imperative commit messages:
```
Update README with latest projects
Add skills section to profile
Fix broken badge URL
```

### Pushing changes
```bash
git push -u origin <branch-name>
```

## Branch Workflow

- Default branch: `main`
- Feature/AI branches follow the pattern: `claude/<description>-<id>`
- Always push AI-generated changes to the designated feature branch, then open a PR to `main`.

## Notes for AI Assistants

- This repo has no build system, test suite, or CI pipeline unless one has been added since this file was written.
- When adding content to `README.md`, match the existing tone, formatting, and section order already present in the file.
- Avoid introducing unnecessary files or directories outside the scope of a profile repository.
