# Transito

Umbrella repo: each project is a Git submodule with its own `AGENTS.md`.

## Submodule pointers

This repo records each submodule's `main`. Work happens on the submodules' `dev` branches; the pointer here moves only when a submodule's `main` moves.

After a submodule's `main` is pushed, in the same task, record its tip here and push this repo's `main`. Record it without checking out `main` in the submodule, which would pull the local checkout off `dev`:

```sh
git -C <submodule> fetch origin
git update-index --cacheinfo 160000,$(git -C <submodule> rev-parse origin/main),<submodule>
```

Because local checkouts sit on `dev`, `git status` here shows submodules as modified (`M` or ` m`); that is the working state, not something to stage.
