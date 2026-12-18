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
- Review & quality: code-review, pr-review-toolkit, code-simplifier
- Security: claude-security, security-guidance (warns on risky edits)
- Workflow: feature-dev, commit-commands, hookify, claude-code-setup, claude-md-management
- UI: frontend-design

## Commands
<!-- build / test / lint / run commands go here -->
