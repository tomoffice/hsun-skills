# Git Flow Diagram

This diagram illustrates the branch/merge rules that `SKILL.md` enforces:
`features/...` and `hotfixes/...` branch off `develop`/`master` respectively,
`releases/...` is the only path into `master` for regular work, and
`hotfixes/...` is the one exception that merges directly into `master`.

```mermaid
%%{init: { 'gitGraph': { 'mainBranchName': 'master' } } }%%
  gitGraph
      commit id: "0.1" tag: "0.1"
      branch develop order: 3
      checkout develop
      commit
      commit

      branch features/feature-a order: 4
      checkout features/feature-a
      commit
      commit
      checkout develop
      merge features/feature-a

      branch features/feature-b order: 4
      checkout features/feature-b
      commit
      commit
      commit
      checkout develop
      merge features/feature-b
      commit

      branch releases/1.2 order: 2
      checkout releases/1.2
      commit
      commit
      commit
      commit

      checkout master
      branch hotfixes/1.1.1 order: 1
      checkout hotfixes/1.1.1
      commit
      checkout master
      merge hotfixes/1.1.1 tag: "1.1.1"
      checkout develop
      merge hotfixes/1.1.1

      checkout releases/1.2
      commit
      checkout master
      merge releases/1.2 tag: "1.2"
      checkout develop
      merge releases/1.2
      commit

      branch releases/1.3 order: 2
      checkout releases/1.3
      commit
      checkout master
      merge releases/1.3 tag: "1.3"
      checkout develop
      merge releases/1.3
```
