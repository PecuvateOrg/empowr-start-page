# Empowr CIC Landing Page — Non-Negotiables

Read before any work in this repo. Also follow `../NON-NEGOTIABLES.md`.

## Rules

- **This repository is public** (`PecuvateOrg/empowr-start-page`). Never create `DEVLOG.md` or `memory.md` here: both are gitignored, so a copy is silently never committed. Write session entries to `../workspace-docs/empowr-start-page/` in the private Empowr CIC hub.
- Never put live identifiers, unremediated security findings or commercial state in a tracked file. Before adding anything sensitive, read `../CONTEXT.md` and `~/projects/_config/guides/public-repo-collaboration.md`.

## Proposing changes (all contributors, including partner agents)

- Before changing anything, get the latest `master` and work on a new branch. Open a PR into `master`; never push straight to `master`.
- When a PR changes only code, its checks have passed and Jasmine has agreed the change, the partner agent merges it without waiting for the owner. Merging puts it live. Never merge drafts or unfinished work.
- Never ask for credentials.
- This repository has no database route. When a change needs the database, do not add SQL; tell Jasmine it needs the owner.

## Naming Conventions

- CSS classes: kebab-case (`.link-btn`, `.blue-card`)
- File names: kebab-case
- Section comments: `<!-- SECTION N: Name -->`
