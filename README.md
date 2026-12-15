# project-iaa-release

Public release assets for ceenads projects.

Setup page: https://ceenads.github.io/project-iaa-release/setup/

## Private submodules

A regular clone includes the public release files. Each group below requires access to its private repositories. Install Git LFS, then run the relevant command from the project root to check out the pinned versions.

| Group | Command |
| --- | --- |
| Android | `git submodule update --init -- src/android` |
| Server | `git submodule update --init -- src/server` |
