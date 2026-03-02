---
name: create-pr
description: Create a pull request for current branch. Trigger khi user noi "create pr", "tao PR", "open pull request", "pr cho issue #X", "submit PR".
allowed-tools: Bash(git *), Bash(gh *), Read, Glob, Grep
priority: medium
---

# Create PR Skill

## Overview
Tao pull request tu branch hien tai len base branch (main/develop). Skill nay se:
- Phan tich tat ca commits va changes tren branch
- Doc spec issue lien quan de hieu context
- Tao PR title va description tu dong dua tren changes + spec
- Su dung `gh` CLI de tao PR tren GitHub

## Steps (thuc hien tuan tu)

1. Thu thap thong tin branch hien tai
   - Lay branch name: `git branch --show-current`
   - Extract issue number tu branch name (pattern: `feature/hung-#{number}-{slug}`)
   - Xac dinh base branch: `main` (hoac develop neu co)
   - Kiem tra branch da push chua: `git log origin/{branch}..HEAD` (neu loi -> chua push)

2. Doc spec issue lien quan
   - Tim file spec: `specs/issues/{issue_number}-*.md`
   - Doc Acceptance Criteria, Implementation details
   - Dung lam context cho PR description

3. Phan tich changes
   - Lay danh sach commits: `git log {base_branch}..HEAD --oneline`
   - Lay danh sach files thay doi: `git diff --name-only {base_branch}...HEAD`
   - Doc diff chi tiet: `git diff {base_branch}...HEAD` (de hieu noi dung thay doi)
   - Phan loai changes: new files, modified files, deleted files

4. Tao PR title va description
   - **Title format**: ngon gon, < 70 ky tu
     - Neu co issue number: `feat: add basic login (#1)` hoac `fix: validate email format (#1)`
     - Prefix: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:` (theo conventional commits)
   - **Description format**:
     ```
     ## Summary
     - Mo ta ngan gon changes (2-3 bullet points)
     - Lien ket issue: Closes #{issue_number}

     ## Changes
     - Liet ke cac thay doi chinh theo file/feature

     ## Acceptance Criteria
     - Copy tu spec, check nhung criteria da hoan thanh

     ## Test plan
     - Huong dan test thu cong hoac chay automated tests
     ```

5. Push va tao PR
   - Neu chua push: `git push -u origin {branch_name}`
   - Tao PR bang gh CLI:
     ```
     gh pr create --title "{title}" --body "{description}" --base {base_branch}
     ```
   - Neu co issue number -> them `Closes #{number}` trong body de auto-close issue

6. Output ket qua
   - Hien thi PR URL
   - Summary:

     ## PR Created
     - Title: {title}
     - URL: {pr_url}
     - Base: {base_branch} <- {branch_name}
     - Files changed: X
     - Commits: Y
     - Closes: #{issue_number}

## Luu y quan trong
- Luon kiem tra `git status` truoc -> neu co uncommitted changes, nhac user commit truoc
- Khong force push (`--force`) truoc khi hoi user
- Neu PR da ton tai cho branch nay -> bao user va hoi co muon update khong
- Title va description viet bang tieng Anh (code convention)
- Luon them link den issue trong PR body
