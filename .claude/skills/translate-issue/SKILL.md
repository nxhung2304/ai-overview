---
name: translate-issue
description: Translate GitHub issue content to Vietnamese. When user type: "translate issue #1", "dịch issue #2", "comtor #3",...
allowed-tools: mcp__github__get_issue, mcp__github__add_issue_comment
---

Translate a GitHub issue $ARGUMENTS to Vietnamese and add a comment in Github issue

1. Extract issue number from $ARGUMENTS (e.g., #1 -> 1)
2. Fetch the issue using GitHub MCP
3. Read the issue title and body
4. Detect language:
   - If the content is already in Vietnamese -> tell the user "Issue is already in Vietnamese" and stop
   - If the content is NOT in Vietnamese -> continue to step 5
5. Translate the issue title and body to Vietnamese by format
    ```
## 🇻🇳 Bản dịch tiếng Việt

### Tiêu đề
    {translated title}

### Nội dung
    {translated body}
    ```

6. Add a comment to [github-issue] Github issue
