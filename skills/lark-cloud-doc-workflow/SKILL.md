---
name: lark-cloud-doc-workflow
description: Primary MCP-first, folder-first router for Lark MCP and Feishu/Lark cloud-document tasks. Prefer this skill whenever Codex must quickly locate a Lark/Feishu/飞书 cloud folder, operate within a named folder, resolve a cloud resource by title/path/keyword/URL/token, or read, create, update, move, copy, delete, share, export, or manage permissions across docs, Wiki nodes, Drive files/folders, sheets, and related resources. Trigger for requests such as Lark MCP, Lark docs, 找飞书文件夹, 定位云文档 folder, 在某个飞书文件夹内查找, 读飞书文档, 创建/修改/删除飞书文档, or 用 speci 模板.
---

# Lark Cloud Doc Workflow

Use the persistent `lark` MCP server and the user's Feishu identity. Treat the target Drive folder as the routing anchor whenever the user names a folder or folder path. Optimize for one MCP tool call.

Treat this skill as the primary router when a folder or resource must be found or resolved first. After resolving the canonical folder/resource URL, token, and type, route specialized content operations to the relevant `lark-doc`, `lark-wiki`, `lark-drive`, or `lark-sheets` workflow when useful.

## Execution Priority

Always use the persistent `lark` MCP tools first:

- Exact folder title plus listing: call `lark.find_and_list_folder` once.
- Unknown folder title: call `lark.list_root_folders` once.
- Known folder token: call `lark.list_folder` once.
- Folder/resource URL: call `lark.inspect_resource`, then the needed scoped action.
- Document body: call `lark.fetch_doc`.
- Folder-scoped title search: call `lark.search_in_folder`.
- Writes: use `lark.create_doc`, `lark.update_doc`, `lark.move_resource`, or `lark.delete_resource`.

Only use CLI commands if the `lark` MCP server/tools are absent from the session. Never switch to CLI merely because an MCP call returned a normal API/auth/not-found error.

## Fast-Fail Rules

If a CLI fallback produces `CreateProcessWithLogonW failed: 1385`, an automatic approval timeout, or no output:

1. Stop immediately after the first failure.
2. Do not retry with shell, elevated shell, `Start-Process`, Node REPL, filesystem tools, copied runtimes, or temporary parameter files.
3. Report that the persistent `lark` MCP server is unavailable in the current session and ask the user to restart Codex.

Never create a temporary JSON file for a normal Lark task. Never perform cleanup after the requested data has been obtained. Return the answer immediately.

Do not inspect local files, auth status, CLI versions, or unrelated skills during a normal Lark task. Do not update the CLI during the task.

## Folder-First Resolver

When the user names a folder, folder path, folder URL, or folder token, resolve the folder before searching for documents:

0. Treat phrases such as `你的文件夹名称`, `FOLDER_TITLE`, `目标文件夹`, and `<folder>` as placeholders, not literal titles. If the user did not provide a real folder name, list accessible root folders and present a concise choice instead of running a guaranteed-empty search.
1. For a folder URL, call `lark.inspect_resource` once.

2. For an exact folder title and requested listing, call `lark.find_and_list_folder` once. If only the folder identity is needed, call `lark.find_folder`.

The Lark search API limits `--query` to 30 characters. For longer titles, search with a distinctive substring no longer than 30 characters, then match the returned full title.

3. For a folder path such as `Parent/Child/Target`, resolve the first segment, then list each resolved folder's direct children and match the next segment. Do not globally search every segment.
4. Normalize title whitespace and case. If one normalized exact match exists, use it immediately.
5. If multiple folders share the same title, use the requested parent path to disambiguate. Ask the user only when no parent/path clue exists and the next operation is destructive.
6. Once resolved, keep the folder token as the task's routing anchor. Do not search for that folder again during the same task.

Treat a Drive folder and a Wiki hierarchy differently. If the user provides a `/wiki/` URL or says knowledge base/Wiki, resolve and traverse Wiki nodes with `lark-wiki` instead of searching for a Drive `folder`.

List a folder's direct children with `lark.list_folder`. Set `recursive=true` only when the user requests all descendants.

If the folder title is unknown, list the user's root Drive items first, keep only entries with `type=folder`, and return their names/URLs/tokens. Do not end with "not found" before offering the accessible root folders.

Search for a document inside the resolved folder with `lark.search_in_folder`.

The workflow is never anchored to a specific document. Do not hardcode test document titles or tokens.

## Direct Resource Resolver

Use this only when the user does not identify a folder:

1. For any resource URL, use `lark.inspect_resource` once. It unwraps Wiki URLs and returns the canonical token and type.
2. For an exact folder title, use `lark.find_folder`.
3. Normalize title whitespace and case. Use a unique exact match immediately.
4. If multiple exact matches exist, use the most recently edited result for read-only tasks. Ask which result to use before destructive operations.
5. Only run a broader second search when the first result set is genuinely insufficient.

## Core Actions

### Read

Call `lark.fetch_doc`.

For large documents, parse `.data.markdown` and extract the requested headings or table rows. Do not rely on truncated terminal rendering.

### Create

Call `lark.create_doc`.

Resolve the target folder first and create directly inside it. Use `--wiki-space` or `--wiki-node` instead of `--folder-token` when creating in Wiki.

### Update

Call `lark.update_doc`.

Use the narrowest supported mode: `append`, `overwrite`, `replace_range`, `replace_all`, `insert_before`, `insert_after`, or `delete_range`.

### Delete

First resolve the canonical token/type with `lark.inspect_resource`, then call `lark.delete_resource` with `confirm=true`.

For Wiki nodes use `wiki +node-delete`. Treat an explicit user request to delete the named resource as authorization. Confirm when the target is ambiguous or the request is not clearly destructive.

### Route Other Types

- Wiki structure or membership: use `wiki +node-*`, `wiki +space-*`, and `wiki +member-*`.
- Sheets content: resolve with `drive +search`, then use the `lark-sheets` skill/commands.
- Drive files/folders, moves, copies, exports, comments, and permissions: use `drive` shortcuts or APIs.
- For operations not exposed by the persistent `lark` MCP tools, explain the missing capability instead of beginning a long CLI fallback chain.

## Permission Preflight

Do not run an auth preflight during normal document tasks. Execute the requested MCP tool immediately. Diagnose authorization only after an authentication/permission error.

If scopes are missing, report the exact missing scopes. Do not begin an authorization flow unless the user asks to fix permissions.

## Performance Contract

For a folder-scoped task:

1. Prefer exactly one `lark.find_and_list_folder` call.
2. For other workflows, use at most two Lark MCP calls unless the user requested multiple operations.
3. Reuse resolved tokens for all remaining operations.

For a direct document read with a URL/token, run one `lark.fetch_doc` call.

Once the requested result is available, respond immediately. Do not clean up, update, verify again, or perform optional follow-up work.

## Output And Safety

- Report the resolved folder title, folder URL/token, and scoped result. For document actions, also report document title, URL, canonical token/type, and update time when available.
- Do not expose access tokens, refresh tokens, app secrets, cookies, or CLI configuration secrets.
- Execute create/update/delete/share/permission changes only when the user explicitly requests them; use dry-run first only when the target or effect is uncertain.
- Ignore CLI update notices during user tasks.
