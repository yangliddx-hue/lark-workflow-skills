# Lark Workflow Skills

Initial release of the `lark-cloud-doc-workflow` Codex skill.

## What Was Pushed

This first push contains one skill only:

- `skills/lark-cloud-doc-workflow/SKILL.md`
  - The main workflow instructions for Lark/Feishu cloud-document work.
  - Routes folder-first and MCP-first operations for docs, Wiki nodes, Drive files/folders, and sheets.
  - Covers resource resolution by title, path, URL, or token.
  - Defines guardrails for create, update, move, copy, delete, export, share, and permission-management tasks.
- `skills/lark-cloud-doc-workflow/agents/openai.yaml`
  - OpenAI agent metadata for making the skill discoverable by Codex.

No authentication secrets, access tokens, cookies, or local CLI configuration files are included.

## Skill Purpose

Use `lark-cloud-doc-workflow` when Codex needs to locate, read, create, update, move, copy, delete, export, share, or manage permissions for Lark/Feishu cloud resources.

The workflow is designed around these principles:

- Resolve the folder or resource first.
- Prefer persistent Lark MCP tools before shell-based fallbacks.
- Keep the resolved folder token as the routing anchor during a task.
- Route specialized content operations to the relevant Lark doc, wiki, drive, or sheet workflow when needed.
- Confirm before destructive operations.

## Install

Copy the skill directory into the local Codex skills directory:

```powershell
Copy-Item -Recurse -Force .\skills\lark-cloud-doc-workflow $env:USERPROFILE\.codex\skills\
```

Restart Codex after installation so the skill list is reloaded.

## Repository Layout

```text
.
|-- README.md
`-- skills
    `-- lark-cloud-doc-workflow
        |-- SKILL.md
        `-- agents
            `-- openai.yaml
```
