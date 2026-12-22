# Transito

Umbrella repo: each project is a Git submodule with its own `AGENTS.md`.

## Submodule pointers

This repo records each submodule's `main`. Work happens on the submodules' `dev` branches; the pointer here moves only when a submodule's `main` moves, and it moves on its own: a push to a project's `main` runs its `notify-transito.yml`, which triggers `.github/workflows/sync-submodules.yml` here to commit the new tip. A daily run catches anything missed.

To record a tip right away, run it by hand: `gh workflow run sync-submodules.yml -R TechSupportz/transito`. Pull this repo before committing here, since the workflow pushes to `main`.

Local checkouts usually sit on `dev`, so their commits differ from the ones recorded here. That is the working state: don't stage submodule pointers.
