---
name: translate-issue
description: Sync spec file to github issue. When user type: "Sync issue #1", "sync spec #1",...
allowed-tools: mcp__github__get_issue, mcp__github__add_issue_comment

---
# Overview
Sync spec file content to GitHub issue as comments.

## Steps

1. Extract issue number from user input. If not provided, extract from current branch name (e.g., `feature/hung-#1-add-basic-login` -> 1)
2. Find spec file matching the issue number using glob pattern `specs/issues/{number}-*.md`
3. Read the spec file content
4. Add **two comments** to the GitHub issue (owner: nxhung2304, repo: ai-overview):

   **Comment 1 - Vietnamese translation:**
   ```
   ## 🇻🇳 Spec - Bản dịch tiếng Việt

   {translated spec content to Vietnamese}
   ```

   **Comment 2 - Original language (English):**
   ```
   ## 🇬🇧 Spec - Original

   {original spec content as-is from the file}
   ```

5. Show the user links to both comments when done
