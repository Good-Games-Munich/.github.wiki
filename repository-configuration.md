The following will describe how we configure repositories to work with our workflows. This documentation aims to document the GitHub specific parts like actions, secrets etc.

## Services

### GitHub actions

TBD.

#### Secrets

| Name | Description |
| ---- | ----------- |
| `-`  | TBD         |

#### Environments

| Name         | Description     | Configuration     |
| ------------ | --------------- | ----------------- |
| `production` | Released build. | GitHub's defaults |

### General

| Name                                  | Value  |
| ------------------------------------- | ------ |
| `Automatically delete head branches ` | `true` |

### Branch protection rules

#### `main`

Not specified rules means I use the default.

| Name                                                               | Value  |
| ------------------------------------------------------------------ | ------ |
| `Require a pull request before merging`                            | `true` |
| `Require approvals`                                                | `true` |
| `Dismiss stale pull request approvals when new commits are pushed` | `true` |
| `Require status checks to pass before merging`                     | `true` |
| `Require branches to be up to date before merging`                 | `true` |
| `Require conversation resolution before merging`                   | `true` |
| `Require linear history`                                           | `true` |
| `Do not allow bypassing the above settings`                        | `true` |
