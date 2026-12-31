# AGENTS.md

Notes for coding agents working in this repository.

- This repository is public. Commit no secrets, private paths, machine details
  or code and details from private repositories. Models stay generic.
- Each top-level folder is one Blood package, pinned to Blood 0.0.28 in its
  `package.blood`. Commit `package.lock`; let `blood pkg lock` write it.
- Before committing, run `blood check`, `blood test` and `blood lint` in each
  package you changed. All three must pass.
- A model's rules are tested by exploring its states with the `verify`
  package. When you add a rule, add a test that holds with the rule and a
  control test that fails without it.
- Work on a feature branch and open a draft pull request. `main` only changes
  through pull requests.
- Use Conventional Commits.
