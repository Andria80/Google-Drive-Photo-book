# CLAUDE.md - AI Assistant Guide for Google-Drive-Photo-book

## Project Overview

**Google-Drive-Photo-book** is a project for creating photo books from Google Drive photos. The repository is in its initial setup phase.

- **Repository**: [Andria80/Google-Drive-Photo-book](https://github.com/Andria80/Google-Drive-Photo-book)
- **Visibility**: Public
- **Status**: New project - initial development

## Repository Structure

This is a newly initialized repository. As the project grows, this section should be updated to reflect the directory layout and key files.

```
Google-Drive-Photo-book/
├── CLAUDE.md          # This file - AI assistant guide
└── ...                # Project files to be added
```

## Getting Started

### Prerequisites

_To be determined as the project takes shape. Likely requirements:_

- Authentication credentials for Google Drive API
- A runtime environment (Node.js, Python, or similar)
- Package manager for dependency installation

### Setup

_Setup instructions will be added once the tech stack and project structure are established._

## Development Workflow

### Branching Strategy

- `main` — stable, production-ready code
- Feature branches — use descriptive names (e.g., `feature/google-drive-auth`, `feature/photo-layout-engine`)
- Bug fix branches — prefix with `fix/` (e.g., `fix/image-loading-error`)

### Commit Conventions

- Write clear, concise commit messages focused on the "why"
- Use imperative mood (e.g., "Add photo grid layout" not "Added photo grid layout")
- Keep commits atomic — one logical change per commit

### Pull Requests

- Keep PRs focused on a single feature or fix
- Include a summary and test plan in the PR description
- Ensure all checks pass before merging

## AI Assistant Guidelines

### General Principles

1. **Read before editing** — Always read existing files before proposing changes
2. **Minimal changes** — Only modify what's necessary to accomplish the task; avoid unnecessary refactoring
3. **No speculative abstractions** — Don't add features, helpers, or configurations beyond what's requested
4. **Security first** — Never commit secrets, API keys, or credentials; use environment variables and `.env` files (which should be `.gitignore`d)
5. **Test your work** — Run any available tests and linters before considering a task complete

### Google Drive API Considerations

- Never hardcode OAuth credentials or API keys in source files
- Store sensitive configuration in environment variables or a `.env` file
- Add `.env` to `.gitignore` if not already present
- Follow Google's API usage guidelines and rate limits
- Handle API errors gracefully with appropriate user feedback

### Code Style

_Code style guidelines will be defined once the tech stack is chosen. Until then:_

- Follow the conventions of the chosen language/framework
- Be consistent with existing code patterns
- Prefer readability over cleverness

### File Naming

- Use lowercase with hyphens for file names (e.g., `photo-book-generator.js`)
- Use standard conventions for the chosen framework (e.g., PascalCase for React components)

## Key Concepts

### Expected Feature Areas

Based on the project name, the likely core features include:

1. **Google Drive Integration** — Authenticate with Google Drive, browse and select photos
2. **Photo Selection & Organization** — Allow users to pick, order, and group photos
3. **Photo Book Layout** — Arrange photos into book-style layouts with templates
4. **Export/Output** — Generate a final photo book (PDF, printable format, or web view)

### Sensitive Data

The following should **never** be committed to the repository:

- Google API credentials / OAuth client secrets
- User tokens or session data
- `.env` files containing secrets
- Any personally identifiable information (PII) from users' Google Drive

## Troubleshooting

_Common issues and solutions will be documented here as the project matures._

## Dependencies

_Dependencies will be listed here once `package.json`, `requirements.txt`, or equivalent is added._

---

_Last updated: 2026-04-10_
