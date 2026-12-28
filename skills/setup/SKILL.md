---
name: stage0-setup
description: Prepare a local Stage0 Launch session before its MCP service exists.
---

# Try Stage Zero

Proposed public page copy

> Bring an idea or open a project. Run Launch on your computer and explore your first design question by voice or text. You choose what gets shared.
>
> **Get the Codex setup skill** · **Review prerequisites**

Distribute this reviewed Markdown separately from the image so Codex can use it before Launch starts. The page, installer and MCP discovery described here are proposals.

1. Ask which local folder to use. Inspect it without modifying files. Check Docker client and daemon with `docker version`, Compose with `docker compose version`, and availability of the local port. Explain failures and resume at the failed check.
2. Ask which automation account should act. Verify the authenticated API login with `gh api user --jq .login` using the actual credential intended for Launch. Compare to the expected login. Check the selected remote and SSH host configuration with `ssh -T git@github.com` or its configured alias. Check the greeting even when GitHub returns a nonzero exit. Stop on mismatch. Never substitute a personal account.
3. Separate registry pulls from repository access. Package read may suffice for private images. Verify target repository read and write rights separately. Organization repository creation, workflow changes and package publishing need their own permission checks only when requested. SSH cloning proves none of the API grants. Leave deletion disabled.
4. Use a credential manager or owner-only secret file. Never request a token in chat, echo it, commit it or paste it into a command. Disable tracing. Supply only required environment variables through the local launcher. Explain that Docker socket access grants extensive host control. Review the image, mount and intended operations with the user.
5. For today's Flask app use the [quick start](../../README.md#quick-start) with credentials loaded securely and the port bound to loopback. For the proposed image, use the same single Docker run pattern with an approved version, then verify local HTTP readiness and the advertised MCP endpoint. Do not assume the current image offers MCP.
6. Connect the user's client to the verified local endpoint. List tools and packaged skills, inspect versions and requirements, then read the selected workflow. If discovery fails, report the missing capability and retain the launchpad. Continue with [start or resume](../../docs/design-center.md#start-or-resume) only when ready.
