---
description: One-time setup -- verify Atlassian + Microsoft 365 + n8n connectivity, sanity-check the SharePoint structure, and register the hourly weekday board-sweep schedule.
argument-hint: (no args)
---

# /setup-copilot

Run this once after installing the plugin. It walks the lawyer through:

1. Confirming connectivity to the three integrations the copilot needs (Atlassian, Microsoft 365, n8n)
2. Sanity-checking the SharePoint structure (10 matter-type folders + the shared `_knowledge/` folder under `myPOS Legal/`)
3. Registering the hourly weekday (07:22 to 20:22 Europe/Sofia) scheduled run for `/triage-board`, after confirming the cadence with the user
4. Doing a one-shot end-to-end smoke test of the n8n filing workflow, and checking that the policy files scheduled runs fall back to (`sla-policy.md`, `two-touch-rule.md`, `config.md`) are on SharePoint at the plugin's version
5. Confirming that unattended runs will not be blocked by permission prompts (the plugin's `hooks/hooks.json` hook), and printing the optional explicit permission snippet

> **Tool naming:** Microsoft 365 and Atlassian tools may be mounted under a session-specific server prefix. Match tools by suffix (`sharepoint_search`, `read_resource`, `outlook_email_search`, `getJiraIssue`, ...). If a tool named in this file does not exist under any prefix, say so; do not invent a tool name.

> **No local Desktop tree, no local cache.** The Copilot files everything to SharePoint via the n8n `Legal Copilot` workflow (workflow ID `VAKq9Bra0RA0SdCO`, webhook `https://myposai.app.n8n.cloud/webhook/legal-copilot-filing`). Knowledge state lives in a single SharePoint memory file: `myPOS Legal/Claude skills memory/Copilot/_knowledge/legal_copilot_memory.md`. There is nothing to mirror to your Desktop.

Subsequent runs are idempotent -- they re-verify connectivity and the SharePoint structure without changing anything.

---

## Step 1: Sanity-check the SharePoint structure

Use `mcp__microsoft-365__sharepoint_folder_search` (or `sharepoint_list_items`) on the legal site to verify each top-level folder exists under `Shared Documents/myPOS Legal/`:

- `NDAs/`
- `Contract Reviews/`
- `Regulatory Questions/`
- `Corporate Changes/`
- `Projects/`
- `KYC Support/`
- `GTCs/`
- `Materials Reviews/`
- `Claims/`
- `Inspection Support/`
- `Claude skills memory/Copilot/_knowledge/`

For any folder that's missing, surface a one-line warning. Do NOT create folders here -- the n8n workflow will create matter folders on first use, and the maintainer creates the `Claude skills memory/Copilot/_knowledge/` folder out-of-band.

If the `legal_copilot_memory.md` file is missing, surface a warning -- the n8n workflow will recreate it on first filing run, but the maintainer should ideally seed it with a header.

---

## Step 2: Register the scheduled run

Use the `mcp__scheduled-tasks__create_scheduled_task` tool to register:

- **Name:** `legal-copilot-board-sweep`
- **Cron:** `CRON_TZ=Europe/Sofia 22 7-20 * * 1-5` (hourly, weekdays, business hours Sofia; confirm the cadence with the user before registering, and use the prompt in `docs/prompt-templates.md` template 7)
- **Command:** `/triage-board`
- **Description:** `Hourly legal board sweep, weekdays 07:22 to 20:22 Sofia time.`

If a task with this name already exists, prompt the user to choose: keep existing, replace, or skip.

Print:

```
Scheduled run registered:
  Name: legal-copilot-board-sweep
  When: hourly, weekdays 07:22 to 20:22 Europe/Sofia
  Action: /triage-board
  Manage: /schedule list  |  /schedule delete legal-copilot-board-sweep
```

---

## Step 3: Smoke test

Try the following and report success/failure for each:

1. **Atlassian MCP (read):** `mcp__atlassian__searchJiraIssuesUsingJql` with `project = LEGAL AND statusCategory != Done`, limit 1.
2. **Atlassian MCP (write):** read-only check for now -- do not create a test ticket. Verify the user has comment and edit rights (tools with suffix `addOrEditJiraIssueComment` or `addCommentToJiraIssue`, and `editJiraIssue`) by reading any LEGAL ticket and confirming the user appears in the issue's `assignee` candidate list.
3. **Microsoft 365 / Outlook (read):** `mcp__microsoft-365__outlook_email_search` with `top: 1`. Read access to the legal mailbox is required for `/triage-inbox`.
4. **Microsoft 365 / Outlook (draft-create):** create a tiny throwaway draft titled `[Legal Copilot smoke test {timestamp}]` in `AI Drafts`, then delete it. Failure here means `/triage` cannot deposit drafts.
5. **Microsoft 365 / SharePoint (read):** `mcp__microsoft-365__sharepoint_read_file` against `myPOS Legal/Claude skills memory/Copilot/_knowledge/legal_copilot_memory.md`. Failure means triage cannot load shared knowledge.
6. **n8n Legal Copilot workflow:** call `mcp__n8n__execute_workflow` against workflow `VAKq9Bra0RA0SdCO` with a synthetic minimal payload:

   ```json
   {
     "type": "webhook",
     "webhookData": {
       "method": "POST",
       "body": {
         "case_id": "SMOKETEST-{timestamp}",
         "case_folder": "_smoke-test",
         "documents": [
           {
             "filename": "smoketest.txt",
             "content_base64": "U21va2UgdGVzdCBmcm9tIC9zZXR1cC1jb3BpbG90Lg==",
             "mime_type": "text/plain"
           }
         ],
         "memory_instructions": "**Smoke test from /setup-copilot.** Verifies n8n -> SharePoint write path. Safe to delete."
       }
     }
   }
   ```

   Verify the response has `success: true` and the smoke-test folder appears under `myPOS Legal/_smoke-test/SMOKETEST-{timestamp}/`. Print the SharePoint URL so the maintainer can delete it. If `success: false`, print the workflow error verbatim.

7. **Devil's advocate skill:** verify the skill is available (the `triage-reviewer` subagent will fail loudly if not).

8. **Policy files on SharePoint:** scheduled runs often cannot read `${CLAUDE_PLUGIN_ROOT}/knowledge/` and fall back to copies in `Claude skills memory/Copilot/_knowledge/` (`/triage` Step 1, `/triage-board` Phase 1). For each of `sla-policy.md`, `two-touch-rule.md` and `config.md`: find it with `sharepoint_search` (query = the filename, result under `/myPOS Legal/`, never `/myPOS Legal 1/`), read it with `read_resource`, and compare its `Policy version:` line with the bundled copy's. Report one of: `OK (0.5.0)`, `MISSING -- copy knowledge/{file} from the plugin to the _knowledge folder`, or `STALE ({sharepoint version} on SharePoint, {plugin version} in plugin) -- replace it`. A missing or stale file does not stop setup, but the hourly sweep would run on built-in defaults until it is fixed, so print the warning in the summary.

> **Why a real n8n write smoke test:** the workflow is the only sanctioned write path. We need to know NOW (during setup) if it's broken, not at the next hourly sweep when it can't file outputs.

---

## Step 4: Permissions for unattended runs

A plugin cannot ship permission rules: the `permissions` key in a plugin's `settings.json` is dropped on install (only `agent` and `subagentStatusLine` are kept). Up to 0.4.9 the Copilot shipped such a list and scheduled runs were auto-declining draft, SharePoint and Jira calls.

Since 0.5.0 the plugin ships a `PreToolUse` hook instead (`hooks/hooks.json`, explained in `hooks/README.md`). It auto-allows the Copilot's read, draft-create, Jira and n8n tools under any server prefix, and never the send or direct SharePoint-write tools. User and organisation `deny` / `ask` rules still win over it.

What to do here:

1. Confirm the hook is loaded: the smoke-test calls in Step 3 (items 1, 3, 5, 6) should have run **without a permission prompt**. If any of them prompted, say which tool name prompted (the full `mcp__...` name) so the maintainer can extend the hook's matcher.
2. Tell the user that if a scheduled run still prompts for the built-in tools (`Bash`, `Read`, `Write`, `Edit`, `Glob`, `Grep`, needed to build the `.docx`), they can paste `docs/permissions-snippet.json` into their own `.claude/settings.local.json`. Print the path, not the whole file.
3. If an organisation policy sets any Copilot tool to `ask`, say so: the hook cannot override it and unattended runs will stop at that tool.

---

Print a final readiness summary:

```
Setup complete.

✓ Atlassian connection: OK
✓ Microsoft 365 / Outlook (read + draft-create): OK
✓ Microsoft 365 / SharePoint (read shared memory): OK
✓ n8n Legal Copilot workflow (write to SharePoint): OK
  Smoke folder: https://mypos0.sharepoint.com/sites/legal/Shared Documents/myPOS Legal/_smoke-test/SMOKETEST-{timestamp}/
  (Safe to delete -- test only.)
✓ Scheduled run: hourly, weekdays 07:22 to 20:22 Europe/Sofia
✓ Devil's advocate skill: available
✓ Policy files on SharePoint: sla-policy OK (0.5.0) | two-touch-rule OK (0.5.0) | config OK (0.5.0)
✓ Permission hook: no prompts during the smoke test
  (Built-in tools: add docs/permissions-snippet.json to .claude/settings.local.json if a scheduled run prompts for Bash/Read/Write.)

You can now run:
  /triage <TICKET-KEY>      -- triage one ticket
  /triage-inbox             -- triage unread emails
  /triage-board             -- sweep all To-Do tickets
  /file-to-sharepoint <KEY> -- file a ticket's documents to SharePoint
  /reply-and-close <KEY>    -- send a reviewed draft and close the ticket

If anything failed above, share the error with the AI Transformation team.
```

---

## Hard rules

- NEVER write directly to SharePoint via the M365 MCP -- the M365 SharePoint write path is unreliable in this deployment. All writes go through the n8n workflow.
- NEVER skip the n8n smoke test -- if the workflow is broken, surface it during setup, not during the next board sweep.
- NEVER seed local files on the lawyer's Desktop -- there is no local cache anymore.
- NEVER create the SharePoint top-level folders -- the maintainer creates them out-of-band so service-account permissions stay narrow. The setup script only verifies they exist.
- NEVER skip the scheduled-task registration without surfacing why -- without it, the board does not get swept overnight.
- NEVER skip the policy-file check (Step 3 item 8) -- a stale `sla-policy.md` on SharePoint silently changes every due date the morning sweep sets.
- NEVER put permission rules in the plugin's own `settings.json` -- they are dropped on install. The hook in `hooks/hooks.json` is the only mechanism that reaches a lawyer's machine; explicit rules belong in the user's `.claude/settings.local.json`.

