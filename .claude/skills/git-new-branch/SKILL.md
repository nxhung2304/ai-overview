---
name: feature-issue
description: Feature a Github issue
allowed-tools: Git, 
---

Feature a GitHub issue $ARGUMENTS following our coding standards.

1. Read the issue description
2. Understand the requirements
1. Generate slug: lowercase, replace space by -, remove special chars.
2. Branch = feature/hung-#{issue_number}-{slug}
3. Checkout to develop and git pull origin develop
3. Run git checkout -b {branch-name}
