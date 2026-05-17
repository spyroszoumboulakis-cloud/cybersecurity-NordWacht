# GitHub Issues & Milestones Management Guide for AI Agents

This guide provides explicit instructions for AI development agents working on this project. To maintain a structured and transparent development process, you MUST follow these procedures for every task you undertake.

## 1. Pre-Task Verification (Always Check First!)
Before writing any code or executing a task, check the current state of GitHub issues to avoid duplicating work.
- Use the `search_issues` or `list_issues` tools to search for existing issues related to your task.
- Check if an existing issue is already assigned to a milestone.

## 2. Creating New Issues
If no issue exists for the task at hand, create one immediately using the `issue_write` (method: 'create') tool.
- **Title**: Provide a clear, concise, and descriptive title.
- **Body**: Describe the problem or feature in detail. Include acceptance criteria if applicable.
- **Labels**: Add relevant labels (e.g., `bug`, `enhancement`, `documentation`).
- **Milestone**: If the user has specified a milestone or if one logically applies based on the current context, associate the issue with that milestone.

## 3. Progress Tracking & Updates
As you work on a task, keep the associated GitHub issue updated.
- **Comments**: Use the `add_issue_comment` tool to log significant findings, architectural decisions, or blockers.
- **Status**: If you complete parts of an issue, update the issue body to check off any task lists.
- **Milestones**: Ensure the milestone progress is aligned with the issue's completion status. Ask the user if a milestone needs to be created or updated.

## 4. Pull Requests and Issue Linking
When creating a Pull Request for your work using `create_pull_request`:
- Always reference the issue number in the PR description using closing keywords (e.g., `Fixes #123`, `Resolves #45`, `Closes #89`). This ensures the issue is automatically closed when the PR is merged.
- Add a comment to the original issue linking to the newly created PR.

## 5. Completing the Task
When the task is finished and verified:
- If a PR was used with closing keywords, ensure it was merged.
- If no PR was used, manually close the issue using the `issue_write` tool (method: 'update', state: `closed`, state_reason: `completed`).
- Add a final comment summarizing the resolution or the changes made.

---

**Agent Directive:** Read this document at the start of every session. Confirm the target repository coordinates (`owner/repo`) and the current active milestone before beginning execution to ensure everything is tracked properly.
