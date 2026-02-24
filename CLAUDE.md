# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Project Overview

**Repository**: LucaArg/TestLuca
**Status**: Newly initialized — no source code has been added yet.

This is an empty git repository. The sections below serve as a template to be filled in as the project takes shape. Update this file whenever significant project decisions are made (language, framework, tooling, conventions).

---

## Repository Structure

```
TestLuca/
└── (empty — to be populated)
```

Update this section once source files are added. Use a tree-style layout and briefly describe the purpose of each top-level directory and key files.

---

## Development Setup

### Prerequisites

_List required tools, runtimes, and versions here (e.g., Node.js >= 20, Python >= 3.11, Go 1.22, Docker, etc.)_

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd TestLuca

# Install dependencies (update command once tooling is chosen)
# e.g., npm install / pip install -r requirements.txt / go mod download
```

### Environment Variables

_Document required environment variables here. Provide an `.env.example` file in the repo root and reference it._

```bash
cp .env.example .env
# Edit .env with your local values
```

---

## Common Commands

_Fill in once build tooling and scripts are defined._

| Task | Command |
|------|---------|
| Install dependencies | _TBD_ |
| Run development server | _TBD_ |
| Run tests | _TBD_ |
| Lint / format | _TBD_ |
| Build for production | _TBD_ |

---

## Testing

_Describe the testing approach once a framework is chosen._

- **Framework**: _TBD_
- **Test location**: _TBD_
- **Run all tests**: _TBD_
- **Run a single test**: _TBD_

When writing tests, follow existing patterns for test file naming and structure.

---

## Code Style and Conventions

_Define conventions once a language and linter are chosen. Examples below:_

- Follow the linter/formatter configuration committed to the repo (e.g., ESLint, Prettier, Black, gofmt).
- Do not disable linter rules without a code comment explaining why.
- Prefer explicit over implicit: clear variable names, no magic numbers, documented non-obvious logic.
- Keep functions small and single-purpose.

---

## Git Workflow

### Branch Naming

- Features: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Chores / maintenance: `chore/<short-description>`
- AI-generated work: `claude/<description>`

### Commit Messages

Use short, imperative-mood subject lines (≤72 characters):

```
Add user authentication endpoint
Fix null pointer in payment processor
Update dependencies to latest patch versions
```

### Pull Requests

- Keep PRs focused on a single concern.
- Include a description of what changed and why.
- Link to the relevant issue if one exists.
- Ensure all CI checks pass before requesting review.

---

## Architecture Decisions

_Record significant architectural choices here as they are made. Include the rationale and any alternatives that were considered._

| Decision | Choice | Rationale |
|----------|--------|-----------|
| _(none yet)_ | — | — |

---

## Key Contacts and Resources

- **Repository**: [LucaArg/TestLuca](https://github.com/LucaArg/TestLuca)
- **Issue tracker**: _Link to issues_
- **Documentation**: _Link to additional docs if any_

---

## Notes for AI Assistants

- This repository is empty. Do not assume any framework, language, or tooling unless explicitly told.
- When the first code is added, update this CLAUDE.md to reflect the actual structure, commands, and conventions.
- Prefer editing existing files over creating new ones.
- Do not introduce code that wasn't requested; keep changes minimal and focused.
- Always read a file before editing it.
- Do not commit secrets, credentials, or `.env` files.
- Use the branch naming convention above for all work (`claude/<description>` for AI-generated branches).
