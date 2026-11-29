# Local git-cicd check bumps a plan unit branch

> Captured: 2026-11-29

## What was happening

Solo session for gsv-3405 (a words-only unit delivering into `plan/git-dev-4ed0`, which must not bump the version). Running `.vendored/pkg/git-cicd/git-cicd check` (and `check --setup`) locally ran `version-check` (`git-semver check-bump`) against `main` and committed `chore: bump version (root 0.5.0 -> 0.5.1)` in the checkout each time; I had to `git reset --hard` it away twice.

## Headache

Running git-cicd check locally on a unit branch that must not bump (it delivers into plan/**) still runs version-check against main and auto-commits a patch bump. A unit branch targeting plan/** should skip version-check locally, or the local check should default to --no-fix.
