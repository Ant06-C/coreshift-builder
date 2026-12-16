# Coreshift Builder

This public repository contains only the manual GitHub Actions workflow used to build the private Coreshift iOS app.

- Source repository: `Ant06-C/coreshift` (private)
- Source branch: `integration/embedded-boxedwine-nojit`
- Runtime: pinned BoxedVN / BoxedWine IA-32 interpreter, no JIT
- Runner: standard GitHub-hosted `macos-15` runner
- Output: unsigned IPA uploaded to a private prerelease in `Ant06-C/coreshift`

## One-time setup

Create a fine-grained personal access token with access to **only** `Ant06-C/coreshift` and repository permission **Contents: Read and write**. Add it to this repository as an Actions secret named `CORESHIFT_TOKEN`.

Do not put the token in source files, workflow inputs, commits, or chat messages.

## Build

Open **Actions → Build private Coreshift IPA → Run workflow**.

The workflow runs only when manually dispatched. It does not run on pushes or pull requests. It checks out the private integration branch, builds the unsigned iOS app, and publishes the IPA as a prerelease in the private Coreshift repository.

The IPA is experimental. A successful build does not prove that Tattletail works or performs acceptably on an iPhone.