# Workflows

The GitHub Actions workflows that the public Hackers Hostel repositories share.

**A merge into `main` here is live in every repository straight away**, with write access to their pull requests.
Review changes with that in mind.

## Pull request

[`pull-request.yml`](.github/workflows/pull-request.yml) thanks people for their first pull request in the
organization and invites them to Discord. Each person is welcomed once, whichever repository they start with. Bots and
members of the organization are skipped. The message and the Discord link are in that file.

GitHub blocks `pull_request_target` in public repositories unless an Actions policy allows it. The organization needs
one (Settings, Actions, Policies) that allows that event for `.github/workflows/pull-request.yml` in every public
repository. Without it, nobody is welcomed.

To use it in another public repository, add `.github/workflows/pull-request.yml` there:

```yaml
name: Pull request

on:
  pull_request_target:
    types: [opened]

permissions: {}

jobs:
  pull-request:
    permissions:
      pull-requests: write
    uses: HackersHostel/workflows/.github/workflows/pull-request.yml@main
```

A new job, such as code review, goes into `pull-request.yml` here. If it needs another trigger, more permissions or a
secret, each repository's file has to allow that too.

Never check out or run a pull request's code in these workflows: they run with write access, even for a stranger's fork.
