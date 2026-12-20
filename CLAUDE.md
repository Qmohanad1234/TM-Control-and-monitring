# TM Control and Monitoring

## Project status
New repository. Update this file as the stack, structure and commands are decided.

## Working rules for Claude
- Read the relevant code before changing it; keep changes small and focused.
- Run the project's tests and linters before committing (add the commands below once they exist).
- Never commit secrets (.env, keys, credentials). Use environment variables.
- Validate all external input; prefer parameterized queries; avoid shell injection.
- Before opening a PR, run `/code-review` and `/security-review`.

## Installed plugins (see .claude/settings.json)
Kept lean so sessions start fast; each plugin is fetched and loaded on every new cloud session.
- Review & quality: pr-review-toolkit (built-in `/code-review` and `/simplify` cover the rest)
- Security: claude-security, security-guidance (warns on risky edits); built-in `/security-review`
- Workflow: feature-dev, commit-commands
- Removed for startup speed: code-review, code-simplifier (duplicate built-ins), hookify, claude-code-setup,
  claude-md-management, frontend-design. Re-add one in `enabledPlugins` when it is needed.

## Commands
<!-- build / test / lint / run commands go here -->
