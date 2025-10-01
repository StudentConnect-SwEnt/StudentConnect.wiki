# Branches
We follow standard git branch naming conventions.
### Basic Rules

* Lowercase and Hyphen-separated: Stick to lowercase for branch names and use hyphens to separate words. For instance, feature/new-login or bugfix/header-styling.
* Alphanumeric Characters: Use only alphanumeric characters (a-z, A-Z, 0–9) and hyphens. Avoid punctuation, spaces, underscores, or any non-alphanumeric character.
* No Continuous Hyphens: Do not use continuous hyphens. feature--new-login can be confusing and hard to read.
* No Trailing Hyphens: Do not end your branch name with a hyphen. For example, feature-new-login- is not a good practice.
* Descriptive: The name should be descriptive and concise, ideally reflecting the work done on the branch.

### Prefixes

* Feature Branches: These branches are used for developing new features. Use the prefix feature/. For instance, feature/login-system.
* Bugfix Branches: These branches are used to fix bugs in the code. Use the prefix bugfix/. For example, bugfix/header-styling.
* Hotfix Branches: These branches are made directly from the production branch to fix critical bugs in the production environment. Use the prefix hotfix/. For instance, hotfix/critical-security-issue.
* Release Branches: These branches are used to prepare for a new production release. They allow for last-minute dotting of i’s and crossing t’s. Use the prefix release/. For example, release/v1.0.1.
* Documentation Branches: These branches are used to write, update, or fix documentation eg. the README.md file. Use the prefix docs/. For instance, docs/api-endpoints.

# Commits
* Commit subject have a maximum of 50 characters, and body a maximum of 72 characters.
* They must be written in lower case and in imperative mood.
* The body must explain what has been done and why, not how.
* The subject and body must be separated by a blank line.