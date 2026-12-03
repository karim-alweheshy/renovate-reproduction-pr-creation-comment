# Creation-time PR comment reproduction

Proposal: https://github.com/renovatebot/renovate/discussions/48604

## Current behavior

Renovate has no `prCreationComment` option. Without that option, it creates the dependency PR without the requested comment. `automergeComment` instead delegates merging to another bot after merge-readiness checks.

## Expected behavior

With the proposed patch, the `is-number` 5.0.0 → 6.0.0 update PR receives the literal `/example-review` comment on creation. A later update or rebase does not repeat it. No bot handles this example command.

This repository disables auto-merge and creates draft dependency PRs so the example remains available to inspect. The implementation’s unit tests separately check that enabling platform auto-merge passes the same platform options with and without the comment setting.

The target version is fixed to keep the example reproducible.

## Run

From the proposed Renovate source checkout, after `pnpm install`, provide a GitHub token that can update this reproduction repository and run:

```sh
export RENOVATE_PLATFORM=github
export RENOVATE_ENDPOINT=https://api.github.com/
export RENOVATE_ONBOARDING=false
export RENOVATE_REQUIRE_CONFIG=required
pnpm start karim-alweheshy/renovate-reproduction-pr-creation-comment
```

Set `RENOVATE_TOKEN` securely in the environment. The proposed option is not available in released Renovate; use the PR checkout. A baseline run with the option will report unknown configuration.
