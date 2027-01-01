# AGENTS.md

This is the special `.github` repository of the **Kitsune-Architecture**
organisation. It holds no code of Kitsune: it is what GitHub shows and shares
for the whole organisation.

| Path | What it is |
|---|---|
| `profile/README.md` | The front page of the organisation on GitHub |
| `.github/workflows/` | Reusable workflows (Dart CI, Flutter CI), called as `Kitsune-Architecture/.github/.github/workflows/<file>@main` |
| `CONTRIBUTING.md` | How to contribute to any repository of the organisation: signing off the commits (DCO), and what an agent cannot do. GitHub shows it in every repository without its own |
| `.github/workflows/dco.yml` | The check that every commit of a contribution is signed off. Every repository calls it |
| `ISSUE_TEMPLATE/spec-change.yml` | The *Spec change* issue template, the default for every repository of the organisation |
| `ISSUE_TEMPLATE/open-case.yml` | The *Open case* issue template: a case no rule covers and how a project solved it. `kitsune_check_dart` links to it by its file name |

## The norms

- **Nothing here repeats what has a source.** The versions of the specification
  and which one is current live in `versions.yaml` of
  [`kitsune-architecture`](https://github.com/Kitsune-Architecture/kitsune-architecture),
  and the specification itself in its `docs/` and its site. The profile says
  what Kitsune is and where to go, and links there.
- **What the profile does repeat** (the name of the current version and the
  link to the site) **must match `versions.yaml`**. When the current version
  changes there, it changes here in the same round.
- **Only repositories that exist are named or linked.** One that is only
  planned is not linked as if it existed.
- **An agent never signs off a commit.** Only a person can certify the DCO
  (`CONTRIBUTING.md`): never write `Signed-off-by`, nor run `git commit -s`.
- **The *Spec change* template lists the real repositories downstream** and
  what a change to the specification has to update in them: `versions.yaml`,
  the English translation, the example and its tag.
- **The reusable workflows pin their versions** (Dart, Flutter): a new release
  must not break a build on its own.
- **Nothing private**: no names of private projects or people, no internal
  branches or plans, no dated decisions.
- **What Kitsune says is not decided here.** A question about the
  specification is asked of the maintainer, and a change to it is a
  *Spec change* issue in `kitsune-architecture`.

To apply Kitsune in a project, read *Kitsune with agents* on the site of the
specification, not this file.
