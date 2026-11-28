# Auto Version

## 1. Overview

Auto Version is an automated versioning system for GitHub repositories, responsible for interpreting versioning policies, validating changes throughout the Pull Request lifecycle, and executing releases once changes have been merged.

The solution is divided into three independent repositories:

1. **automation-core:** A shared core responsible for interpreting configurations, calculating versions, and performing general operations.
2. **pr-validation:** Automation that runs while a Pull Request is open, responsible for validating versioning rules and preparing the changes.
3. **auto-version:** Automation that runs after a Pull Request is merged, responsible for finalizing the versioning, creating tags, and executing releases.

This separation ensures that each project has a specific responsibility, preventing code duplication and facilitating the independent evolution of each component.

## 2. Repository Architecture

### 2.1. automation-core

`automation-core` serves as the central library for the ecosystem.

Its purpose is to house all logic that does not depend directly on a specific GitHub event.

It should have no knowledge of the Pull Request lifecycle, nor should it decide when a release should occur. Instead, it provides reusable functionality for the other projects.

**Responsibilities:**

- Loading and validating configuration files.
- Applying default values ​​and resolving configurations.
- Interpreting versioning policies.
- Identifying and interpreting labels.
- Calculating version increments.
- Managing rules for change accumulation.
- Resolving templates and custom formats.
- Generating version and tag representations.
- Validating conditions for release.
- Performing general operations on files and versions.
- Providing shared structures and interfaces. **Configuration**

The core must interpret a centralized configuration file, for example:

` .github/auto-version.yml `

The configuration must allow for the definition of:

- Version format.
- Labels for classifying changes.
- Classification sources, such as issues and Pull Requests.
- Increment policy.
- Behavior when no classification exists.
- Files that receive the calculated version.
- Publication strategies.
- Publication labels.
- Settings for stable releases and pre-releases.

The core will also be responsible for resolving the templates used within these fields.

For example:

```yaml
version:
tag_format: "$MAJOR.$MINOR.$PATCH"

release:
final:
tag_format: "v$VERSION"

prerelease:
identifier: rc
tag_format: "v$VERSION-$IDENTIFIER.$NUMBER"
```

The templating mechanism must be generic, allowing different features to use the same interpolation rules.

The available variables will depend on the resolution context. The system must not execute shell commands or evaluate arbitrary expressions.

**Architectural principle:** `automation-core` provides tools and rules. Other repositories decide when to use them.

### 2.2. pr-validation

`pr-validation` will be responsible for processing open Pull Requests.

Its objective is to prevent changes that lack proper classification from being merged, and to prepare the information required for versioning in advance.

It will be triggered by events such as:

- Opening a Pull Request.
- Updating a Pull Request.
- Changing labels.
- Reopening a Pull Request.
- Updating information from related issues, where applicable.

**Execution flow**

1. Receive the event from GitHub.
2. Load the repository configuration.
3. Validate the configuration using `automation-core`. 4. Identify the issues related to the Pull Request.
5. Check the labels on the Pull Request and the related issues.
6. Identify the versioning classification.
7. Verify whether a classification is mandatory.
8. Calculate the projected version.
9. Prepare the version files.
10. Record the validation result on GitHub.

**Versioning validation**

The system must verify whether the change requires a version classification.

If `allow_no_version_change` is disabled, a Pull Request without a valid classification must fail validation.

Example:

```text
Pull Request: #42

Classification found:
- version:minor

Current version:
- 1.4.2

Projected version:
- 1.5.0

Status:
- Validation passed
```

If no classification is found:

```text
Pull Request: #43

Classification found:
- None

Status:
- Validation failed

Reason:
- Versioning classification is mandatory.
```

The validation must appear as a GitHub status check, allowing branch protection rules to prevent merging until the requirements are met.

**Preparation of version files**

Once the projected version has been calculated, the system can update the files configured under `version_files`.

The idea is to record
