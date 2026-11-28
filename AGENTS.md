# AGENTS.md — Pijonier `site`

The project's web site, served by a Cloudflare Worker. The org-wide rules (language, public and generic, commits, git workflow) are in
[`pijonier/.dev`](https://github.com/pijonier/.dev/blob/main/AGENTS.md) and apply here; what to
build, and in what order, is in [`pijonier/spec`](https://github.com/pijonier/spec).

## Scope

- The site's pages and the Worker that serves them.

## Commit scopes

`scopes.json`: `site`, `worker`, `docs`, `ai`, `ci`, `deps`.
