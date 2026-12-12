# Transito workspace

Clone all four projects at the commits pinned by this repository.

```sh
git clone --recurse-submodules https://github.com/TechSupportz/transito-workspace.git
cd transito-workspace
```

| Project | Directory | Development branch |
| --- | --- | --- |
| Flutter app | transito_flutter | dev |
| API server | transito-server | dev |
| MRT data | transito-mrt-data | dev |
| Landing page | transito-landing | main |

After pulling workspace changes, run `git submodule update --init --recursive` with clean submodules to check out the pinned commits.

Fresh clones start with detached submodule HEADs. Switch to a branch inside the relevant project before editing. Commit and push changes there first, then stage the project directory in the workspace and commit the updated pointer.
