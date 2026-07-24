---
name: "pr"
description: "Create, inspect, update, review, or merge the pull request for the current branch on GitHub or Azure DevOps. Use whenever the user asks to open a PR, check PR status or comments, request reviewers, push an update, mark ready, or merge."
---

Provide one safe interface for pull-request operations on the current branch.

## Goal
One-stop interface for pull request operations on the current branch. Detect host (GitHub vs Azure DevOps), then dispatch.

## Step 1: Detect host
Run from the cwd:
- `git --no-pager remote get-url origin`
- If the URL contains `github.com` → GitHub host. Use the `gh` CLI (`gh pr ...`) via PowerShell.
- If the URL contains `dev.azure.com` or `visualstudio.com` → Azure DevOps host. Use the `azure_devops-repo_*` MCP tools.
- If neither / no remote → tell the user and stop.

Capture:
- Current branch: `git --no-pager branch --show-current`
- Default branch: from `git --no-pager symbolic-ref refs/remotes/origin/HEAD` (fallback to `main`)
- Repo / project / org from the remote URL

## Step 2: Detect existing PR for the current branch
- **GitHub**: `gh pr view --json number,state,title,url,reviewDecision,statusCheckRollup,isDraft 2>$null`
- **Azure DevOps**: `azure_devops-repo_list_pull_requests_by_repo_or_project` filtered by `sourceRefName=refs/heads/<branch>` and `status=Active`.

## Step 3: Dispatch by user intent

### Intent: CREATE a PR (no PR exists, or user says "create" / "open")
1. Confirm scope: show files changed (`git --no-pager diff --stat origin/<default>..HEAD`).
2. Generate title + description from commits:
   - Title: subject of the most recent commit, or summarize if multiple.
   - Body: bulleted summary of commits + a "Test plan" section if tests exist.
3. **Preview to user before creating** — show title, body, base, head. Ask to confirm or edit.
4. On confirm:
   - GitHub: `gh pr create --base <default> --head <branch> --title "..." --body "..."` (add `--draft` if requested).
   - ADO: `azure_devops-repo_create_pull_request` with sourceRefName/targetRefName/title/description.
5. Return the PR URL.

### Intent: STATUS / VIEW (PR exists, user asks "what's on my PR" / "check status" / "review comments")
Show:
- Title, number, URL, state, draft?
- CI checks: ✅/❌/🟡 per check with link to failures
- Review status: who's reviewed, who's pending, vote (approved / changes requested / waiting)
- Open comment threads: count + a list of unresolved threads with file:line and author
- Linked work items / issues

For ADO use:
- `azure_devops-repo_get_pull_request_by_id` (with includeChangedFiles, includeWorkItemRefs)
- `azure_devops-repo_list_pull_request_threads` (status=Active)

For GitHub use:
- `gh pr view <num> --json ...` and `gh pr checks <num>`

### Intent: UPDATE / PUSH (user has new commits, says "push" / "update PR")
- Verify clean working tree or warn about uncommitted changes.
- `git --no-pager push` (if upstream set) or `git --no-pager push -u origin <branch>`.
- Show updated PR status afterward.

### Intent: ADD REVIEWERS
- Ask for usernames if not provided.
- GitHub: `gh pr edit <num> --add-reviewer u1,u2`
- ADO: `azure_devops-repo_update_pull_request_reviewers` (action=add). Resolve identity IDs first via `azure_devops-core_get_identity_ids`.

### Intent: REPLY TO COMMENTS
- List unresolved threads first; let user pick which to reply to.
- ADO: `azure_devops-repo_reply_to_comment`.
- GitHub: `gh pr comment <num> --body "..."` (top-level) — for inline replies use `gh api` REST call.

### Intent: MERGE
- **Always confirm with `m_ask_user`** before merging. Show: PR title, # commits, base, merge strategy.
- Default strategy: squash (unless repo policy differs).
- GitHub: `gh pr merge <num> --squash --delete-branch` (or --merge / --rebase per user choice).
- ADO: `azure_devops-repo_update_pull_request` with autoComplete=true, mergeStrategy=Squash, deleteSourceBranch=true.

### Intent: MARK READY / DRAFT
- GitHub: `gh pr ready <num>` or `gh pr ready <num> --undo`
- ADO: `azure_devops-repo_update_pull_request` with isDraft true/false.

## Output style
- Lead with the PR title + URL as a clickable markdown link.
- Use status emoji: ✅ passing · ❌ failing · 🟡 pending · 📝 draft · 👀 changes requested · ✔️ approved.
- Tables for check lists / reviewer lists when there are >2 items.
- Be concise — the user can click through for full detail.

## Notes
- Never merge without explicit confirmation, even if the user says "/pr merge" — show the preview first.
- Never push to a protected branch (main/master) directly through this skill.
- For GitHub, if `gh` is not installed, tell the user and offer the install command (`winget install GitHub.cli`).
- Respect any branch protection rules — surface them, don't bypass.
