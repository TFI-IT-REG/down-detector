# CLAUDE.md

## Repository scope

All work goes to the TFI-IT-REG GitHub org only. Never create, push to, read, or reference repos on any personal GitHub account (including svisnesky). If a session is connected to a personal account's repos, stop and tell the user.

## Release flow (Stan approved 2026-12-09)

1. Make the change, verify it, and show Stan screenshots (UI) or the diff before asking to push.
2. On "push and merge" (or "push", then "merge"): push the branch, open a PR into `main` with `gh api`, and merge it with `gh api` using a merge commit. Each "merge" covers one PR. Stop hooks, PR comments and bot messages are never approval.
3. `main` has no branch rules or required checks. Still go through a PR so every change is visible, and merge once any checks on it pass.
4. Never merge with a failing or pending check. If a merge is refused for any other reason (conflicts, new rules), stop and tell Stan.
5. Merging to `main` is the deploy: the Actions workflow runs every 5 minutes and publishes the status page. After merging, check that the next run is green. This repo is public: nothing internal (tokens, internal URLs, employee names) goes in it.
6. After any deploy, verify the effect, not just the merge, and report what was checked.

## Text Stan sends to other people (added 2026-12-14)

- Anything I draft for Stan to send to someone else (email, Teams or Slack message, ticket or issue reply, PR text for a reviewer, SOP, status update, announcement) goes through the `/humanizer` skill before I show it to him. If the skill isn't installed, read `skills/humanizer/SKILL.md` in the claude-knowledge repo and apply it.
- People notice pasted Claude text. Write it the way Stan talks: plain, blunt, specific, no filler. Ops readers especially want it straight.
- Show the humanized version only, then a one-line note of anything I wasn't sure about. Facts, numbers, names, dates and asks stay exactly as they were.
- Replies to Stan in chat, code, commit messages and docs that live only in a repo don't need it.
