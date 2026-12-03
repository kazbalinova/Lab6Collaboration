# Git Branch Workflow

## Project Description

This project demonstrates Git branch management and commit conventions. It was created as part of a practical laboratory assignment.

The project focuses on using three main types of branches: `main`, `develop`, and `feature/*`.

## Development Setup

### Requirements
- Git
- Visual Studio Code
- GitHub account

### Repository initialization

```bash
git init -b develop
```

### Author configuration

```bash
git config user.name "Aiken Kazbalinova"
git config user.email "your-email@example.com"
```

### Merge configuration

```bash
git config branch.main.mergeoptions "--no-ff"
git config branch.develop.mergeoptions "--no-ff"
```

## Branching Strategy

- `main` — stable and tested releases.
- `develop` — integration branch.
- `feature/*` — development of new features.

## Commit Convention

Commit messages follow the Conventional Commits guideline.

## Additional Guidelines

See the additional branching and commit guidelines provided with the laboratory assignment.

## CI/CD (Laboratory 9)

This repository combines the existing Lab 6 collaboration project with the CI/CD workflow pattern demonstrated in [Anelya's Lab 9 repository](https://github.com/darkhanovvvnnaa/9-Lab).

The GitHub Actions workflow in `.github/workflows/ci-cd.yml` runs on pushes and pull requests targeting `main` or `master`, and can also be started manually. The `build` job copies the existing `index.html` into `dist/` and checks that the built file is present and has a `<title>` tag. After a successful push, the `deploy` job runs as a conditional learning step. It prints a deployment message and does not publish the site to a hosting service.

The earlier `html-check.yml` workflow remains in place, so the repository keeps its original HTML check alongside the full CI/CD pipeline.
