# Git Branching Strategy

## Overview

SWYNEX DevTrack follows a structured Git branching strategy to maintain code quality, support parallel development, and ensure stable releases.

## Branch Types

| Branch | Purpose |
|---|---|
| main | Contains stable, release-ready code. |
| develop | Integrates completed features before release. |
| feature/* | Used to develop new application features. |
| bugfix/* | Used to resolve application defects. |
| hotfix/* | Used for urgent fixes to production releases. |

## Workflow

1. Developers create feature branches from `develop`.
2. Changes are implemented and tested independently.
3. Completed features are pushed to GitHub.
4. Pull requests are created against `develop`.
5. Changes are reviewed and merged after successful checks.
6. Once development is complete, `develop` is merged into `main`.
7. Releases are tagged using semantic versioning.

## Branch Naming Convention

Examples:

- `feature/add-task`
- `feature/automated-testing`
- `bugfix/task-validation`
- `hotfix/critical-error`

## Commit Message Convention

This project follows Conventional Commits.

Examples:

- `feat: add task creation functionality`
- `fix: handle invalid task identifiers`
- `test: add task manager unit tests`
- `docs: update branching strategy`
- `chore: configure development environment`

## Protection Rules

The `main` branch should be protected against direct changes. Pull requests and successful automated checks should be required before merging.

## Objective

This strategy ensures traceable development, controlled integration, collaborative workflows, and reliable releases.