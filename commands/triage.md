---
description: Triage a single Jira ticket or pasted email -- classify, dedupe, draft, three-pass review (legal -> Devil's advocate -> business), set Jira fields, auto-assign, file to SharePoint via n8n, post.
argument-hint: <TICKET-KEY | jira URL | pasted email>
---

# /triage

Triage a single legal request end-to-end. The ticket does **not** move to Done -- the lawyer reviews the draft (in the AI Triage Jira comment and the SharePoint .docx), then runs `/reply-and-close` to file the sent reply and close.

## Constants

- Atlassian Cloud ID: `fb47470f-f5c2-44bc-8182-f2a22f059adb`
- Projects watched: `LEGAL`
- n8n filing workflow ID: `VAKq9Bra0RA0SdCO`
- Shared memory file: `myPOS Legal/Claude skills memory/Copilot/_knowledge/legal_copilot_memory.md`
- Team routing config: `${CLAUDE_PLUGIN_ROOT}/knowledge/team-routing.md`

> **Tool naming:** Microsoft 365 and Atlassian tools may be mounted under a session-specific server prefix. Match tools by suffix (`sharepoint_search`, `read_resource`, `outlook_email_search`, `getJiraIssue`, ...). If a tool named in this file does not exist under any prefix, treat that step per its own fallback instructions -- do not invent a tool name.

## Input

`$ARGUMENTS` is one of:
- A Jira ticket key (e.g., `LEGAL-4321`)
- A Jira URL (extract the issue key from the path)
- Raw email content (subject + body + sender)

If `$ARGUMENTS` is empty, ask the user what to triage.

---

## Step 0: Preflight

Before reading the ticket, confirm the three connectors this command depends on:

1. **n8n** (required): call the tool whose suffix is `search_workflows` with query `Legal Copilot`. If the tool is missing, or the call is refused or errors, stop here. Say: "Triage not started: n8n connector unavailable ({error}). Nothing was changed on {key}." In an unattended run, send a push notification with the same sentence. Do not edit Jira fields, do not post comments. (Between 25 and 27 Nov 2026 the connector's sign-in had lapsed; 14 tickets got Jira fields but no AI Triage comment, no filing and no draft while every hourly run reported success.)
2. **Microsoft 365** (optional): call `get_granted_scopes`. On failure continue; attachments and Outlook drafts are skipped and the reason is recorded.
3. **Jira** (required): `getJiraIssue` on the ticket. On failure stop as in 1.

Record `triage_metadata.preflight = {n8n: ok|failed, m365: ok|failed, jira: ok|failed, draft_tool: present|absent}`.

---

## Step 1: Load shared knowledge from SharePoint

The Microsoft 365 connector has no direct path-read tool. Read the shared memory file with this exact pattern:

1. `sharepoint_search` with query `legal_copilot_memory`.
2. Take the result whose `webUrl` contains `/myPOS Legal/`. **IGNORE any result under `/myPOS Legal 1/` (trailing " 1") -- that is the old private copy and must never be read or cited.**
3. `read_resource` with the returned `uri`.

Plus the bundled seed knowledge in `${CLAUDE_PLUGIN_ROOT}/knowledge/`:

- `patterns.md` -- learned rules from lawyer feedback
- `feedback-log.md` -- correction history (seed)
- `team-routing.md` -- assignment rules (read by the auto-assign skill in Step 7)
- `sla-policy.md` -- SLA tiers and due-date rules (Step 4b)
- `two-touch-rule.md` -- resolution paths and the 3-question cap (Step 4b)
- `config.md` -- intake form URLs (section "Intake forms (beta)")

**Fallbacks (in order):**
- SharePoint memory read fails -> continue with the seeds and surface a one-line warning.
- `${CLAUDE_PLUGIN_ROOT}/knowledge/` unreadable (app-internal path; common in scheduled runs) -> fetch `team-routing.md`, `patterns.md`, `sharepoint-map.md`, `sla-policy.md`, `two-touch-rule.md` and `config.md` from the SharePoint `_knowledge` folder with the same search + read_resource pattern.
- `sla-policy.md` missing everywhere -> use the `standard` tier (14 days) for every non-critical ticket and `critical` (1 day) for anything with a risk flag; flag it in the final summary.
- Missing there too -> continue with conservative defaults, flag it in the final summary, and suggest `/setup-copilot` to seed them.

---

## Step 2: Fetch the request content

**Jira key provided:** `mcp__atlassian__getJiraIssue` with `responseContentFormat: markdown`. Extract summary, description, reporter, attachments list, existing comments.

**Email pasted:** use the subject, body, and sender directly.

**Intake form submissions** (`docs/n8n-intake-form.md`) arrive as a **comment** starting with an `Intake-Form:` line on a ticket that already has an AI Triage comment (the automatic intake invite went out as touch 1). The form does not ask who the requester is: they are the requester of the original ticket, so read the original description and the form comment together. (A few tickets from the first beta day, 29 Oct 2026, carry the block in the ticket description instead; read it the same way.)

Read the labelled fields as given facts. Do not ask the requester again for anything the form already answers; a form answer of `Not sure` counts as a gap to assume or ask about in Step 4b.

**Attachment gate:** if the ticket's substance lives in an attachment (scanned letter, PDF) and its text cannot be extracted from Jira in this session, STOP and tell the lawyer exactly which file to attach in chat. Do not classify from the summary alone.

---

## Step 3: Deduplication check

JQL search for open near-duplicates:

```
project = LEGAL AND statusCategory != Done AND summary ~ "{key terms}"
```

Scan recent `## Case:` entries inside `legal_copilot_memory.md` for >90% similarity too.

| Finding | Action |
|---|---|
| Duplicate of an open ticket | Link as "is duplicated by", merge content, transition new ticket to Done. Stop. |
| >90% match to a closed ticket | Note for Step 4 (adapt the previous response). Continue. |
| Conflict (same matter, contradictory asks) | Link both as "relates to", flag, escalate. Stop. |
| New request | Continue. |

**Re-triage cap:** if the ticket already carries an `## AI Triage` comment and there is NO human comment after it, do NOT run a fresh triage. If the SLA is breached, post one single escalation line mentioning the assignee; otherwise report "already triaged, awaiting lawyer" and stop. Two system comments the n8n `Legal Intake` workflow posts are recognised by their first line, whatever account authored them: `Intake-Invite: sent` (the automatic form invitation went out; the ticket is waiting for the requester) does NOT lift the cap; `Intake-Form:` (the form answers arrived) is the requester's reply and lifts it: re-triage with the new facts, and on this second pass never send the form again.

---

## Step 4: Classify using the matching legal-triage skill

Pick exactly one of the 10 published legal-triage skills based on the matter and invoke it by its FULL published name, `anthropic-skills:legal-triage-{type}` (nda, contract-review, regulatory-question, corporate-change, project, kyc, gtcs, materials-review, claims, inspection-support). The `mypos-legal-copilot:legal-triage-*` entries in the skill list are pointer stubs with no playbook: never invoke them. For NDAs use `anthropic-skills:legal-triage-nda`, never `legal:triage-nda` (the Anthropic legal plugin's generic NDA skill, which can also trigger on "NDA"). If the loaded text says "STUB", retry with the `anthropic-skills:` prefix; if that also fails, set `human_review_required = true` and note the missing skill.

The chosen skill produces structured output: matter type, priority, SLA suggestion, jurisdiction, risk flags, missing-info questions, recommended action, draft response. The skill's SLA suggestion is an urgency signal only; Step 4b sets the real SLA.

**Risk gates (hard rules, never override):**
- Any risk flag (regulator / inspection / claim / tight deadline) -> `human_review_required = true`
- Skill type is `claims` or `inspection_support` -> `human_review_required = true`
- Confidence < 0.7 OR ambiguous classification -> `human_review_required = true`

---

**Compliance escalations.** If the reporter is `compliance@mypos.com`, or the request is a Compliance Operations or AML escalation (blocked funds, refund demand, court or police letter forwarded by Compliance), run `anthropic-skills:compliance-legal-desk` on the request before the legal-triage skill. Put its verdict at the top of the Draft Response: `Compliance desk: {handle at desk | go to Legal} (precedent {key or none}, damage {amount or unknown})`. If the desk says "handle at desk", the draft is the desk's answer and `resolution_path = answer_now`. (LEGAL-6213 and LEGAL-6197, 26 Nov 2026: lawyers asked Compliance to re-run cases through the desk skill after the Copilot had triaged them.)

---

## Step 4b: Set the SLA and pick a resolution path

**SLA.** Apply `knowledge/sla-policy.md` to the Step 4 output: pick the tier from priority, critical flags and matter type, then apply the external-deadline rule. Produce `sla_tier`, `sla_days`, `sla_basis`, `external_deadline` and `first_response_target`. Use this `sla_days` everywhere below, never the skill's suggestion.

**Resolution path.** Apply `knowledge/two-touch-rule.md`:

1. Decide whether the ticket is two-touch eligible (tier `standard`, or `high` without a critical flag; not a project, claim or inspection; no `full-track` label).
2. Pick `resolution_path`: `answer_now`, `answer_on_assumptions`, `one_question_round`, or `full_track` (exempt tickets only).
3. On an eligible ticket, split the skill's missing-information list into `questions_to_ask` (blocking, at most 3) and `assumptions` (everything else). Rewrite the draft so it answers on the assumptions, lists them in an **Assumptions** block, asks only `questions_to_ask` in one message, and has no sequential gating. On a `full_track` ticket, `questions_to_ask` is the skill's full missing-information list (no cap) and `assumptions` is empty; Step 10 prints it under "Missing information".
4. **Automatic intake invite** (the one email the Copilot causes to be sent; decided 30 Oct 2026, widened 20 Nov 2026).

   **Trigger test for contract reviews** (matter type `contract_review`, including NDAs, MSAs, SOWs, SaaS, partnership agreements, amendments and renewals). Check these four basics against the ticket, its attachments, any `Intake-Form:` block and the pasted email: the contract file itself (a `.pdf`, `.docx` or `.doc` attachment, or a link to one); the myPOS entity that signs; our role (customer, supplier, partner, distributor); what we are buying, selling or providing under it, in a sentence. A basic is missing when it is absent, when the requester wrote "not sure" or equivalent, or when it can only be guessed. **If two or more are missing, send the intake form, whatever the resolution path.** Do not downgrade to `answer_on_assumptions` to avoid the invite: the signing entity, our role and the subject matter are never acceptable assumptions.

   **Trigger test for regulatory questions** (matter type `regulatory_question`): `resolution_path = one_question_round` with 3 or more blocking gaps.

   **Common guards, both matter types:** `two_touch_eligible = true`; no risk flag and `human_review_required = false`; the ticket has no `intake:form` or `intake:form-sent` label and no `Intake-Form:` / `Intake-Invite:` comment; the requester has a myPOS email address; the form URL in `config.md` is not `TBD`. Exempt tickets (`full_track`, projects, claims, inspections) never get the form.

   When the test passes and the guards hold, do not put the questions in a draft. Call the n8n `Legal Intake` workflow's invite trigger instead:
   ```
   execute_workflow(workflowId: "FicMGfmDaJxaXBym", executionMode: "production", triggerNodeName: "Invite webhook",
     inputs: { webhookData: { method: "POST", body: { ticket_key: "{key}", requester_email: "{requester email}", form: "contract-review" | "regulatory-question" } } })
   ```
   The workflow validates the input, refuses duplicates (label `intake:form-sent`, ticket from the form, ticket done), emails the requester the fixed invitation text from the Legal mailbox with the link prefilled (`docs/n8n-intake-form.md`, "How the invite is sent"), posts an `Intake-Invite: sent` comment and adds the label `intake:form-sent`. The Copilot never writes that email's text. Record the outcome in `triage_metadata.intake_invite`: `sent` (HTTP 200 `success:true`), `skipped: {reason}` (200 with `skipped`), `failed: {detail}` (any other answer, or the workflow inactive), or `not_needed`; and `triage_metadata.intake_invite_basis` = the list of missing basics (for example `["contract file", "our role"]`), empty when not needed. On `sent`, the Step 10 comment also says which basics were missing. On `failed`, fall back to the questions in the draft (max 3) as before and say why in the comment. On `sent`: Step 8 files the Jira attachments and the memory entry only (no draft `.docx`), Step 9 creates no Outlook draft, and the Step 10 comment says the form was sent and that the ticket waits for the answers; the next sweep re-triages when the `Intake-Form:` comment arrives.

Add all of these to `triage_metadata` for Steps 5-8:

```json
{
  "sla_tier": "...", "sla_days": N, "sla_basis": "...", "external_deadline": "YYYY-MM-DD" | null,
  "two_touch_eligible": true | false,
  "resolution_path": "answer_now" | "answer_on_assumptions" | "one_question_round" | "full_track",
  "questions_to_ask": ["..."],
  "assumptions": ["..."],
  "intake_invite": "sent" | "skipped: {reason}" | "failed: {detail}" | "not_needed",
  "intake_invite_basis": ["contract file", "signing entity", "our role", "what we are procuring or providing"]
}
```

---

## Step 5: Devil's advocate review (review pass 1 of 2)

Pass the draft from Step 4b (and the `triage_metadata`, including `two_touch_eligible`, `resolution_path`, `questions_to_ask` and `assumptions`) to the `triage-reviewer` subagent. The subagent runs the published `anthropic-skills:devils-advocate` skill (never the plugin's `devils-advocate-review` stub) and returns `verdict`, `summary`, `findings`, optional `revised_draft`.

If verdict = `revise`: apply the suggested edits, re-run review. Cap at 2 revision passes; if still `revise`, set `human_review_required = true` and pass the latest draft into Step 6.

If verdict = `escalate`: set `human_review_required = true`. Continue to Step 6 anyway -- the business reviewer can still produce a reconciled draft and a clear summary.

---

## Step 6: Business reviewer (review pass 2 of 2)

Pass the latest draft AND the Devil's advocate output AND the triage metadata to the `business-reviewer` subagent (`agents/business-reviewer.md`).

Also include `context`:

```json
{
  "counterparty_name": "{from triage metadata or ticket}",
  "is_strategic_partner": true | false | unknown,
  "deal_size_estimate": "small" | "medium" | "large" | "unknown",
  "open_relationship_tickets": "{count from JQL: counterparty same, statusCategory != Done}"
}
```

If you do not know whether the counterparty is strategic, pass `unknown` -- the agent will surface a `context_gap`.

The agent returns: `verdict`, `business_override`, `summary`, `reconciliations`, `additional_findings`, `final_draft`, `context_gaps`.

**Verdict reconciliation (Devil's advocate + business):**

- Both `approve` -> final verdict `approve`.
- Devil's advocate `approve`, business `revise`, ticket NOT two-touch eligible -> apply the business `final_draft`. Final verdict `approve` (we are within review budget).
- Business `revise` on a two-touch-eligible ticket (an `additional_findings` entry starting `[Interaction budget]`, or the draft still asks more than 3 questions or sets up a multi-step exchange) -> the business reviewer could not bring the draft within budget without changing the legal position. Keep the verdict `revise`, set `human_review_required = true`, use the business `final_draft` as the best available draft, and say in the Step 10 comment that the two-touch budget could not be met. Never report this as `approve`.
- Devil's advocate `revise/escalate`, business `approve` (with `business_override: true`) -> only valid if NO risk flag set. Final verdict `approve`. Surface the override prominently in the Jira comment.
- Either subagent escalates AND risk flag set -> `escalate`. `human_review_required = true`.
- Otherwise default to the more conservative verdict.

The `final_draft` from the business reviewer is what gets filed and posted.

---

## Step 7: Auto-assign and set Jira fields (runs AFTER Step 8)

> **Order.** Run Step 8 (filing) first, then this step, then Step 9 and Step 10. A ticket must never carry labels, a due date or an assignee without the AI Triage comment behind them: between 25 and 27 Nov 2026 the old order (fields, then filing that halted) left 14 tickets looking triaged with nothing behind them. Skip this step entirely when Step 8 halted on a payload error.

Two parallel skill invocations (no comments, just field edits):

### 7a. Auto-assign

Invoke `jira-auto-assign` with:

```json
{
  "ticket_key": "{key}",
  "matter_type": "{from Step 4}",
  "confidence": {from Step 4},
  "human_review_required": {bool},
  "risk_flags": [...],
  "priority": "{Jira priority}",
  "sla_days": {N, from Step 4b}
}
```

The skill returns the assignee chosen and the rule applied. Reassignment of an already-assigned ticket is NOT done by /triage -- only `/triage-board` with last-replier logic does that.

### 7b. Set fields and flag

Invoke `jira-fields-and-flags` with:

```json
{
  "ticket_key": "{key}",
  "priority": "{priority}",
  "sla_days": {N, from Step 4b -- never the skill's suggestion},
  "matter_type": "{...}",
  "risk_flags": [...],
  "human_review_required": {bool},
  "today_iso": "{YYYY-MM-DD}",
  "sla_tier": "{from Step 4b}",
  "resolution_path": "{from Step 4b}"
}
```

The skill sets `priority`, `duedate`, `labels`, and the `Flagged` field directly on the ticket. No comment.

If either skill returns `applied: false` / `assigned: false`, capture the reason and surface it in the Step 10 comment under a `Field-set warnings:` line, then continue.

---

## Step 8: File outputs to SharePoint via n8n (runs BEFORE Step 7)

Invoke `sharepoint-filer` with the business reviewer's `final_draft`, all Jira attachments, and findings from both reviewers (Devil's advocate + business). The filer embeds them as Word comments inside the `.docx`:

- One anchored comment per Devil's advocate finding.
- One anchored comment per business reviewer reconciliation, prefixed `[Business review]`.
- One anchored comment per business reviewer additional finding.
- A verdict summary comment on the document title that includes BOTH the Devil's advocate verdict and the business reviewer verdict.

The filer validates and base64-encodes the draft `.docx` into the workflow's `documents` field. Jira attachments follow `sharepoint-filer` Step 3 item 4: signature / inline images are skipped (image files only: `image001.png` etc., or an image under 20 KB; a non-image file is never skipped because of its size), real attachments up to 6 MB raw (about 8 MB once base64-encoded) go inline in `documents`, and only files over 6 MB go in `documents_from_jira` (the n8n SSRF guard usually blocks those). The filer caps one call at 10 documents and reports the rest in `attachments_not_filed`. A failed attachment never stops the draft from being filed; the filer returns it in `attachments_not_filed`. If the case folder ends up with 0 files, the filer says so and retries once with `documents` only. **Allowed body keys: `case_id`, `case_folder`, `documents`, `text_documents`, `documents_from_jira`, `memory_instructions`. Never pass `file_manifest`, `payload_path` or `documents_from_url`.** Do NOT substitute a `.txt` "receipt" for the real document if base64-inlining feels awkward; the workflow will accept it and "succeed", but the case folder ends up with a receipt and no draft -- this is the failure mode we are trying to eliminate.

**On `success: false`, classify the failure:**

- **Payload rejected by the workflow** (HTTP 400 `validation_failed`, 422 `docx_invalid` / `docx_checksum_mismatch` / `docx_too_small`, 502 `sharepoint_upload_failed`, `document_too_large_to_inline`): fix the payload and retry once. If it fails again, HALT: no fields (Step 7), no draft (Step 9), no comment (Step 10). Surface the workflow error verbatim. A failed filing with a clear error is better than a "successful" filing of a stub that points the lawyer at an empty SharePoint folder. The lawyer can re-run `/file-to-sharepoint LEGAL-XXXX` once the underlying issue is resolved.
- **Connector unavailable** (`error: connector_unavailable`: tool missing, sign-in refused, timeout, HTTP 5xx other than 502): do NOT halt silently. Run Step 7 (fields), skip the draft `.docx` filing, run Step 9 and post the Step 10 comment with the line `Filing: FAILED, reason: {error}. Draft .docx not in SharePoint; re-run /file-to-sharepoint {key} after the connector is reconnected.` Add the label `filing:pending`. Record the same line in the run summary under "Filing failures". In an unattended run, send a push notification naming the keys.

---

## Step 9: Deliver the draft

If `triage_metadata.intake_invite == sent` (Step 4b item 4), there is nothing for the lawyer to send yet: skip this step, and record `Outlook draft: not needed (intake form sent automatically)` in Steps 10 and 11.

Draft delivery has three surfaces, in order of preference:

1. The full draft ALWAYS goes into the "Draft Response" section of the AI Triage Jira comment (Step 10). That comment is the lawyer's primary review surface, and the guaranteed fallback.
2. The annotated `.docx` filed to SharePoint in Step 8 is the editable copy.
3. Native Outlook draft (best effort). Match draft-creation tools by SUFFIX, not by a hard-coded name.
   a. **Subject** must be exactly `[AI DRAFT {ticket_key}] Re: {original subject}`, where the original subject is the request email's subject (or the ticket summary when the request did not come by email). Never create a draft without this prefix: a 14 Oct 2026 draft without it ("RE: URSSAF possible phishing") could not be traced to its ticket.
   b. **Tool:** if you have the original Outlook message id (`Source-Message-Id` in the ticket description, or the pasted email), use the tool whose suffix is `outlook_create_reply_draft` so the draft stays in the thread; otherwise the tool whose suffix is `outlook_create_draft`. Body: the business reviewer `final_draft` as HTML, first line `AI DRAFT - lawyer review required before sending`. Recipients: the original requester only; never add external parties. Never call send tools. Example (new message):
   ```json
   {"subject": "[AI DRAFT {ticket_key}] Re: {original subject}", "body": "{final_draft as HTML with the AI DRAFT banner}", "bodyType": "html", "to": ["{requester email}"]}
   ```
   c. **Verify:** call the tool whose suffix is `outlook_email_search` with `folderName: "Drafts"` and query `[AI DRAFT {ticket_key}]`. No hit: retry the create once and verify again. Still no hit: go to 4.
   d. Include the draft's `webLink` in Steps 10 and 11. The draft lands in the lawyer's own Outlook Drafts folder; it is never sent.
4. n8n fallback, whenever step 3 did not produce a verified draft (draft tool absent, declined, or not found in Drafts after retry). Call `search_workflows` with query `Legal Copilot Draft` once per session; if workflow `zMZJM8RvzluqLIrl` is `active: true`, call it via `execute_workflow` (production, trigger node `Webhook`) with `{"ticket_key": "{key}", "subject": "{original subject, WITHOUT any [AI DRAFT ...] prefix and WITHOUT a leading Re:/RE:/FW:}", "body_html": "{final_draft as HTML with the AI DRAFT banner}", "to": ["{requester email}"]}`. The workflow adds `[AI DRAFT {key}] Re: ` itself (the four drafts of 23 and 24 Nov 2026 had the prefix twice because the plugin sent it too). The workflow drops recipients outside `@mypos.com` unless `"allow_external": true` is passed, and rejects bodies under 200 characters. Verify with `outlook_email_search` (folderName `Drafts`, query `[AI DRAFT {key}]`) and include the `webLink`. If the workflow is inactive or the call fails, record `Outlook draft: NOT created, reason: no draft tool and n8n draft workflow {inactive|unavailable}` and add the key to "Drafts pending" in Step 11 and in the `/triage-board` summary.
5. **Always record one line**, in Steps 10 and 11 and in the `/triage-board` summary: `Outlook draft: created ({webLink})` or `Outlook draft: NOT created, reason: {reason}` where reason is exactly one of: `no draft tool and n8n draft workflow inactive`, `n8n unavailable`, `Microsoft 365 unavailable`, `no requester email`, `not found in Drafts after retry`, `tool declined`, `error: {text}`. Any other wording is a defect (the memory file held 12 variants by 25 Nov 2026). A missing draft never halts the triage (the Jira comment and SharePoint `.docx` are enough), but a missing reason line is a defect: drafts stopped appearing after 14 Oct 2026 and no run said why.

Never call any tool whose suffix is `outlook_send_mail`, `outlook_send_draft` or `outlook_forward_mail`. Creating a draft is allowed; sending is not. The automatic intake invite is not an exception to this line: it is sent by the n8n workflow, never by a Copilot tool.

---

## Step 10: Post the AI Triage Jira comment

Post the comment with the Atlassian tool whose suffix is `addOrEditJiraIssueComment` (newer connector) or `addCommentToJiraIssue` (older connector), `contentFormat: markdown`:

```markdown
---
## AI Triage

**Matter type:** {type} | **AI confidence:** {confidence}%
**Skill used:** {legal-triage-* skill name}
**Jurisdictions:** {jurisdictions or "unspecified"}

**Auto-assigned to:** {assignee_name} ({rule_applied})
**Fields set:** priority={priority}, due={due_date}{if due_date_kept: " (existing date kept; policy would set " + policy_due_date + ")"}, flagged={yes|no}, labels=[{labels_added}]
**SLA tier:** {sla_tier} ({sla_basis}{if external_deadline: ", external deadline " + external_deadline}) | **First response target:** {first_response_target}
**Resolution path:** {resolution_path}{if two_touch_eligible: " (two-touch ticket)"}
{if intake_invite: "**Intake form:** " + (sent: "sent automatically to {requester email} on {date}; waiting for the answers, no draft until then" | skipped: "not sent ({reason})" | failed: "could not be sent ({detail}); questions asked in the draft instead")}

{if risk flags: "**Risk flags:** {flags}"}
{if human_review_required: "**NEEDS HUMAN REVIEW BEFORE SEND**"}
{if similar past ticket: "**Similar past ticket:** {key} -- response adapted from previous matter"}
{if questions_to_ask: "**Asked in the draft (max 3):**\n{questions_to_ask}"}
{if assumptions: "**Assumed, not asked:**\n{assumptions}"}
{if full_track and missing info: "**Missing information:**\n{questions}"}

**Recommended action:** {action}

**Devil's advocate verdict:** {da_verdict} -- {da_summary}
**Business reviewer verdict:** {br_verdict}{if business_override: ' (OVERRIDE applied)'} -- {br_summary}
{if two-touch budget not met: "**Two-touch budget not met:** the draft still needs more than 3 questions or a multi-step exchange; lawyer to decide."}

**Filed to SharePoint:** [{matter_type}/{ticket_key}/]({sharepoint_folder_url})
{list of {filename -> sharepoint_url} for each filed document}
{if attachments_not_filed: "**Attachments not filed:** {filename} ({reason}), ..."}
**Memory file updated:** [legal_copilot_memory.md]({memory_file_url})
**Outlook draft:** {created (subject ...) | NOT created, reason: ...}

---
## Draft Response (for lawyer to review, edit, and send)

{business reviewer final draft | if intake_invite == sent: "No draft yet: the intake form was sent to the requester automatically. The Copilot drafts the answer once the form answers arrive as an Intake-Form: comment."}

---
*Review the Draft Response above (or the SharePoint .docx){if draft webLink: ", or open the [Outlook draft]({webLink})"}. Send your reply from Outlook, then run `/reply-and-close {ticket_key}`.*
---
```

Note: priority, due date, assignee, and flag are NOT repeated here as bullet items above the draft -- those live on the ticket fields now. The "Fields set" line is a one-line confirmation for the audit trail only.

---

## Step 11: Summarise to the user

```
Triage complete for {ticket_key}:
  Matter: {type} | Priority: {priority} | SLA: {sla_tier}, {sla_days}d | Due: {due_date}{if due_date_kept: " (existing date kept)"}
  Path: {resolution_path} | Questions asked: {count of questions_to_ask} | Assumed: {count of assumptions}
  {if intake_invite: "Intake form: " + (sent to {email} | skipped ({reason}) | failed ({detail}), questions asked instead)}
  Assigned to: {assignee_name} ({rule_applied})
  Skill: {legal-triage-skill-name}
  Risk flags: {flags or "none"}
  Devil's advocate: {da_verdict} | Business reviewer: {br_verdict}{if override: ' (override)'}
  Filed: {sharepoint_folder_url}
  Memory: {memory_file_url}
  {if attachments_not_filed: "Attachments not filed: {filename} ({reason}), ..."}
  Outlook draft: {"created (subject [AI DRAFT {key}] Re: ...) " + webLink | "NOT created, reason: {reason} -- draft is in the Jira comment"}
  Jira comment posted; fields set: priority, due, labels, flag.
  {if human_review_required: "Lawyer review required before /reply-and-close"}
```

---

## Hard rules

- NEVER send emails from the Copilot's own tools (`outlook_send_mail`, `outlook_send_draft`, `outlook_forward_mail` are forbidden even though a connector may expose them). The Copilot only creates drafts; the lawyer reviews and sends from Outlook. The draft lives in the Jira comment, the SharePoint .docx, and (when a draft tool is available) the lawyer's Outlook Drafts folder. **The one agreed exception (30 Oct 2026)** is the automatic intake invite of Step 4b item 4: a fixed-text email that the n8n `Legal Intake` workflow sends from the Legal mailbox when `/triage` calls its invite trigger. The Copilot never writes that email and never calls a send tool for it.
- NEVER trigger the intake invite outside the conditions of Step 4b item 4, and never twice on one ticket.
- Match Microsoft 365 tools by SUFFIX. The connected connector exposes `outlook_create_draft` and `outlook_create_reply_draft` (create-draft) and `outlook_email_search` (read); it does NOT expose a tool named `outlook_email_create_draft`. Never invent a tool name; if a needed suffix is absent this session, follow the step's documented fallback.
- NEVER move the ticket to Done. That's `/reply-and-close`'s job.
- NEVER post priority, due date, deadline, flag, or assignee as a Jira comment. Use the fields.
- NEVER skip the business reviewer pass. Three opinions, every time.
- NEVER let `business_override: true` ride if any risk flag is set.
- NEVER fabricate `context.is_strategic_partner` -- pass `unknown` if you do not know.
- NEVER override risk gates.
- NEVER use the legal-triage skill's own SLA suggestion as `sla_days`. `knowledge/sla-policy.md` sets it (Step 4b).
- NEVER put more than 3 questions to the requester in the draft of a two-touch ticket. Everything else is an assumption (Step 4b, `knowledge/two-touch-rule.md`).
- NEVER reassign an already-assigned ticket from /triage. That is `/triage-board`'s job.
- NEVER re-triage a ticket whose last AI Triage comment has no human reply after it (see Step 3 re-triage cap).
- NEVER post the AI Triage comment if the n8n filing was rejected on a payload error (`success: false` with any error other than `connector_unavailable`). The one exception is `error: connector_unavailable` (Step 8): then the comment IS posted, with the `Filing: FAILED` line and the label `filing:pending`.
- NEVER substitute a `.txt` "receipt" for the real `.docx` when calling the filer. If base64-inlining is impossible, the filer must return `success: false` with `error: "document_too_large_to_inline"` and `/triage` must halt.
- NEVER bypass the n8n workflow with a direct M365 SharePoint write.
- NEVER read or cite the old private memory file under `myPOS Legal 1/` (trailing " 1").
- NEVER fall back to local-Desktop saving when n8n fails.
