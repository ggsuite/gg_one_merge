<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Let the merge flow report pull requests to merge by hand

## Motivation

- `MergeFlow` merges a feature branch into the default branch, locally or
  through a pull request with auto-merge. For the pull request it uses
  `DoMerge` and `WaitForMerge` of gg_merge
- When the provider rejects auto-merge or auto-complete, the pull request
  stays open and the flow waits until a person merges it. Only the log said
  so
- gg_merge can now hand such a pull request to a callback. A caller of
  `MergeFlow` had no way to pass one in, because the flow creates the two
  commands itself
- Whoever runs a merge flow should learn about a pull request that needs a
  human without reading the log

## Strategy

- Take the callback at the constructor of `MergeFlow`, like the other
  optional parts
- Hand it to the gg_merge commands the flow creates, and to nothing else
- Leave commands passed in as they are: they bring their own callback
- Make the commands visible, so a test can check where the callback went

## MergeFlow takes onManualMerge

- New optional parameter `onManualMerge` of type `gg_merge.OnManualMerge`
- The `DoMerge` the flow creates gets it; `DoMerge` hands it on to the
  `MergeGit` that creates the pull request and sets auto-merge
- The `WaitForMerge` the flow creates gets it too; it calls it when it
  waits for a pull request without auto-merge
- A `doMerge` or `waitForMerge` passed in keeps its own callback
- Without callback the flow works exactly as before
- The local merge creates no pull request and never calls it

## Getters for tests

- New getters `doMerge` and `waitForMerge` return the gg_merge commands
  the flow works with
- A test creates a `MergeFlow` with a callback and checks that
  `doMerge.mergeGit.onManualMerge` and `waitForMerge.onManualMerge` are the
  same function
- The same test passes a `DoMerge` of its own and checks that the flow
  keeps it
- `CLAUDE.md` describes the hand-over in one line

## index.jsonc

- The repo has an `index.jsonc` now. It sums up what the package does:
  `MergeFlow`, `CreatePullRequest` and `CanMerge`
- It names the packages it uses and why, e.g. gg_merge for `CanMerge`,
  `DoMerge`, `WaitForMerge`, `MergeGit` and `OnManualMerge`

## Dependency updates

- gg_merge 3.11: new types `ManualMerge` (`url` or null, `reason`) and
  `OnManualMerge`. `MergeGit`, `DoMerge` and `WaitForMerge` take an
  optional `onManualMerge`
- `MergeGit` calls it when GitHub rejects auto-merge or Azure DevOps
  rejects auto-complete; a rejected auto-complete is now also logged with
  its reason
- `DoMerge.mergeGit` and the public `onManualMerge` fields make the
  hand-over testable

## Open Points

- The callback tells about a pull request that waits; it is not told when
  the pull request is merged later
- The merge itself stays with a person; the flow keeps waiting for it as
  before
