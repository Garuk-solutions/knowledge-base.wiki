# Git Decorum

Theses are some guidelines for using Git and GitHub. They are not meant to be a comprehensive guide, but rather a set of guidelines to help you get started.

# IMPORTANT Guidelines

This document contains important guidelines for the development of the project.

## Branch Name Convention

The branch name convention is as follows:

| Category | Process | Branch Name |
| --- | --- | --- |
| Feature | New feature | feature/feature-name |
| Work | Work in progress | work/work-name |
| Bug | Bug fix | bug/bug-name |
| Hotfix | Hotfix | hotfix/hotfix-name |
| Release | Release | release/release-name |

## Commit Message Convention

It’s important to have a unified structure to the commit messages. The following structure will make sure that standard release notes are generated at the end of the Sprint using the commit messages. We are following the Conventional Commits guidelines. Please read the link in detail - below is an excerpt.

> The commit message should be structured as follows:
>
> [type]: [subject]
> eg. feat: add new feature
>


| Type | Description |
| --- | --- |
| feat | A new feature |
| fix | A bug fix |
| docs | Documentation only changes |
| style | Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc) |
| refactor | A code change that neither fixes a bug nor adds a feature |
| perf | A code change that improves performance |
| test | Adding missing tests |
| chore | Changes to the build process or auxiliary tools and libraries such as documentation generation |
| fix!: | A bug fix that is not backwards compatible |
| feat!: | A new feature that is not backwards compatible |


### Specification
1. Commits MUST be prefixed with a type, which consists of a noun, feat, fix, etc., followed by the OPTIONAL scope, OPTIONAL !, and REQUIRED terminal colon and space.

2. The type feat MUST be used when a commit adds a new feature to your application or library.

3. The type fix MUST be used when a commit represents a bug fix for your application.

4. A scope MAY be provided after a type. A scope MUST consist of a noun describing a section of the codebase surrounded by parenthesis, e.g., fix(parser):

5. A description MUST immediately follow the colon and space after the type/scope prefix. The description is a short summary of the code changes, e.g., fix: array parsing issue when multiple spaces were contained in string.

6. A longer commit body MAY be provided after the short description, providing additional contextual information about the code changes. The body MUST begin one blank line after the description.
To add a longer commit body use the following code

```
git commit -m "fix: array parsing issue when multiple spaces were contained in string.
```


## Pull Request Guidelines

The following guidelines should be followed while creating a Pull Request:

  * The PR should be created from the branch that is being merged into the `master` branch.
  * The PR should have a title that is descriptive of the changes made.
  * The PR should have a description that is descriptive of the changes made.
  * The PR should have a reviewer assigned to it.
  * The PR should have a label assigned to it.
  * The PR should have a milestone assigned to it.



## Issue Guidelines

The following guidelines should be followed while creating an Issue:

  * The Issue should have a title that is descriptive of the changes made.
  * The Issue should have a description that is descriptive of the changes made.
  * The Issue should have a label assigned to it.
  * The Issue should have a milestone assigned to it.
  * The Issue should have a project assigned to it.

| Issue Type | Description |
| --- | --- |
| Bug | A bug |
| Feature | A new feature |
| Documentation | Documentation |
| Refactor | Refactoring |
| Test | A test |
| Chore | A chore |