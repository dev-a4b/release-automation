# release-automation

This repo holds shared CI workflows for dev-a4b repos.

## `release-tag.yml`: automatic release tags

When a `release/*` or `hotfix/*` PR is merged into `main`, this workflow:

1. **Picks the commit to tag.**
   - Normally it tags the commit the PR created on `main`. Squash merges and merge commits both work.
   - If the code on `main` differs from the release branch head, it tags the release branch head instead, because that is what shipped.
2. **Reads the version** from the version file you configure.
3. **Checks the version against the branch name.** If the branch is `release/X.Y.Z`, the version file must say `X.Y.Z`.
4. **Refuses duplicates.**
   - If the tag already exists on a different commit, the run fails.
   - If the same version is already tagged with a different build number, the run fails.
   - Re-running on the same commit does nothing.
5. **Creates an annotated tag and a GitHub Release.** The notes list every PR merged into the release branch, plus a changelog link from the previous tag.

### Add it to a repo

Create `.github/workflows/release-tag.yml` in your repo:

```yaml
name: Release tag
on:
  pull_request:
    types: [closed]
    branches: [main]
  workflow_dispatch:
    inputs:
      sha: { description: Commit to tag (the shipped build), required: true }
      dry-run: { type: boolean, default: true }

jobs:
  tag:
    if: >-
      github.event_name == 'workflow_dispatch' ||
      (github.event.pull_request.merged == true &&
       (startsWith(github.event.pull_request.head.ref, 'release/') ||
        startsWith(github.event.pull_request.head.ref, 'hotfix/')))
    permissions: { contents: write, pull-requests: read }
    uses: dev-a4b/release-automation/.github/workflows/release-tag.yml@v1
    with:
      version-file: androidApp/build.gradle.kts
      version-name-regex: 'val\s+appVersionName\s*=\s*"([^"]+)"'
      version-code-regex: 'val\s+appVersionCode\s*=\s*(\d+)'
      tag-format: 'v{name}({code})'
      app-name: My App
      sha: ${{ inputs.sha || '' }}
      dry-run: ${{ inputs.dry-run == true }}
```

This file must be on `main` before a release PR merges. Workflows triggered by `pull_request: closed` run the copy on the base branch.

Before you rely on it, do a dry run. Go to **Actions → Release tag → Run workflow**, give the commit your latest existing tag points to, and leave `dry-run` ticked. The summary should show the same tag name and "already on SHA".

### Inputs

| Input | Required | Default | Meaning |
|---|---|---|---|
| `version-file` | yes | | File that holds the version |
| `version-name-regex` | yes | | Regex whose group 1 is `X.Y.Z` |
| `version-code-regex` | no | `''` | Regex whose group 1 is the build number |
| `tag-format` | no | `v{name}` | Tag template; tokens `{name}` and `{code}` |
| `app-name` | no | repo name | Prefix for the Release title |
| `sha` | no | | Commit to tag (manual runs) |
| `check-branch-version` | no | `true` | Compare `release/X.Y.Z` with the file |
| `create-release` | no | `true` | Also create a GitHub Release |
| `dry-run` | no | `false` | Print the plan only; push nothing |

### Version file examples

| Project | `version-file` | `version-name-regex` |
|---|---|---|
| KMP / Android (`build.gradle.kts` val) | `androidApp/build.gradle.kts` | `val\s+appVersionName\s*=\s*"([^"]+)"` |
| Android `gradle.properties` | `gradle.properties` | `^VERSION_NAME=(.+)$` |
| iOS xcconfig | `iosApp/Configuration/Config.xcconfig` | `^MARKETING_VERSION\s*=\s*(\S+)` |
| npm | `package.json` | `"version"\s*:\s*"([^"]+)"` |

### Undo a bad tag

```sh
git push origin ':refs/tags/v1.2.3(45)'
gh release delete 'v1.2.3(45)'
```

### Testing changes to this repo

`.github/workflows/self-test.yml` runs the workflow inside this repo. It reads the fake version file `test/version.gradle.kts` and creates tags named `test-v{name}({code})`, so they never collide with this repo's own `v1` tags.

To test a change:

1. Create a branch named `release/X.Y.Z`.
2. Set the same version in `test/version.gradle.kts`.
3. Open a PR into `main` and merge it.
4. Check the tag, the Release and the job summary.
5. Delete the `test-v*` tags and Releases when you're done.

### Versioning this repo

Callers pin `@v1`. Release fixes as `v1.x.y` and move the `v1` tag to the new release. Breaking changes become `v2`.
