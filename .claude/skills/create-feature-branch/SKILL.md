---
name: create-feature-branch
description: Create a git branch feature, find issue number in github. When user type: feature #issue-number,...
allowed-tools: Bash(git checkout *), Bash(git pull *), Bash(mkdir -p *), mcp__github__get_issue, Write, Bash(touch *)
---

Feature a GitHub issue $ARGUMENTS following our coding standards.

1. Read the issue
- Use Github MCP
2. Understand the requirements
3. Generate slug: lowercase, replace space by -, remove special chars.
4. Branch = feature/hung-#{issue_number}-{slug}
5. Checkout to develop and git pull origin develop
6. Run git checkout -b {branch-name}
7. Create specs/issues folder if not existed

8. Create a file #{issue-number}-#{issue-title}.md in specs/issues/. It will be contain Raw content of issue
