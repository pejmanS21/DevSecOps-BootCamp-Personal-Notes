# Repository Guidelines

## Project Structure & Module Organization

This repository is a DevSecOps bootcamp notes vault. Content is organized by numbered lesson folders, for example `1 - Security Essentials/`, `14 - Secure IaC Pipeline for EKS Provisioning/`, and `20 - Compliance as Code/`. Each lesson folder usually contains the original PDF handout plus related Markdown notes.

Top-level files include `README.md`, which acts as the course index, and `graph.png`, which supports the README. `.obsidian/` contains local Obsidian vault metadata; avoid editing it unless you are intentionally changing vault settings.

## Build, Test, and Development Commands

There is no application build pipeline or automated test suite in this repository. Typical maintenance commands are:

```sh
rg "topic" .
```

Search notes quickly across all Markdown and text files.

```sh
git status --short
```

Review changed and new files before committing.

```sh
markdownlint "**/*.md"
```

Optionally lint Markdown if `markdownlint` is installed locally.

## Coding Style & Naming Conventions

Write notes in Markdown. Keep headings descriptive, use sentence case where practical, and prefer short sections with actionable examples. Preserve the existing lesson-folder naming pattern: `<number> - <lesson title>/`.

Use `.md` for editable notes and keep source handouts as `.pdf`. For Obsidian-style cross references, existing notes use wiki links such as `[[OWASP top 10]]`; preserve that style when editing indexed content.

## Testing Guidelines

For documentation changes, verify links and file references manually. When adding or renaming notes, update `README.md` so the course index remains accurate. Open changed Markdown in Obsidian or a Markdown previewer when layout, images, or tables are important.

## Commit & Pull Request Guidelines

This repository currently has no commit history, so no established commit convention exists. Use concise imperative commit messages such as `Add Kubernetes access cheat sheet` or `Update secrets management notes`.

Pull requests should describe the affected lesson folder, summarize added or revised material, and mention any renamed files or updated links. Include screenshots only when changing images, diagrams, or Markdown formatting that benefits from visual review.

## Security & Configuration Tips

Do not commit credentials, cloud account IDs, tokens, kubeconfigs, or real scan output containing sensitive details. Use sanitized examples in notes, especially for AWS, Kubernetes, Terraform, Vault, and CI/CD topics.
