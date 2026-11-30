# Prompt templates

Reusable prompts for the most common Legal Copilot tasks, built from the weekly usage reviews of 21 Sep, 25 Sep and 2 Oct 2026. Fill the braces, delete lines you do not need. The weekly review re-checks these against real sessions and proposes updates here.

## 1. Single ticket triage

```
/triage LEGAL-{NNNN}
Context Claude cannot see: {e.g. counterparty is a strategic partner / deal size ~EUR X / we already agreed Y by phone}
Output: Jira comment + SharePoint .docx + Outlook reply draft to {requester}.
If filing fails, stop and tell me; do not post the comment.
```

Why: business-reviewer otherwise passes `is_strategic_partner: unknown` and produces a context_gap you then answer in a second round.

## 1b. Single ticket triage (attachments and NDA guard)

```
/triage LEGAL-{NNNN}
Ignore signature images (image001.png etc.). File only: the draft .docx and these attachments: {names or "none"}.
For NDAs use anthropic-skills:legal-triage-nda, not legal:triage-nda.
End the summary with the line "Outlook draft: created / NOT created, reason".
```

Why (weekly review of 23 Oct 2026): signature images sent as Jira attachments made two filings fail on the n8n SSRF guard and left empty case folders; two NDA skills can trigger on "NDA"; Outlook drafts stopped after 14 Oct without any run saying why.

## 2. Contract review / mark-up

```
Review the attached {agreement type} for {myPOS entity} as {our role: customer/supplier/distributor}.
Governing law: {X}. Our must-haves: {liability cap >= 12 months fees, no exclusivity, DPA}.
Deliver: tracked-changes .docx + a 1-page issues list ranked by risk. English only. Do not change commercial terms.
```

Why: contract sessions in the window (Dominaite, Finimid, Alcineo) all hinge on role and entity; stating them up front saves a clarification round.

## 3. Regulatory question

```
Question: {one sentence}.
Entity and licence: {myPOS Limited (CBI EMI) / myPOS Payments Ltd (FCA) / myPOS AD (BNB)}.
Jurisdiction(s): {list}. Date the answer must hold for: {date}.
Answer in chat, max 1 page, cite primary sources with links. Flag anything you could not verify.
```

Why: regulatory sessions in the window (MIA licence, CCA registration, payfac guidance) depend on which licensed entity is asking.

## 4. Translation

```
/translate-contract {file} into {language}. Keep numbering and defined terms.
Bilingual table: {yes/no}. Glossary to follow: {file or "none"}.
```

## 5. Quick check before a long task

```
Before starting, confirm: M365 connected? n8n Legal Copilot reachable? Jira reachable? If any is not, tell me and stop.
```

Use as the first line of any multi-step copilot run; it turns 20-minute failures into 1-minute ones.

## 6. Weekly health check

```
Run the Legal Copilot health check: plugin version vs GitHub, M365 get_granted_scopes, n8n last 7 days of Legal Copilot executions (errors only), newest [AI DRAFT LEGAL-] draft date, Jira read, and the "Policy version:" line of sla-policy.md, two-touch-rule.md and config.md on SharePoint _knowledge vs the plugin copies. Read-only. Report only what changed since last week.
```

Why: the 23 Oct review found version drift (0.4.8 installed, 0.4.9 on GitHub) and a 9-day gap in Outlook drafts that a quick weekly check would have caught. Since 0.5.0 the same drift can happen between the plugin's policy files and their SharePoint copies, which the scheduled sweep falls back to.

## 7. Scheduled board sweep (the prompt of the hourly task, applied 30 Nov 2026)

```
Run /triage-board (mypos-legal-copilot:triage-board). Unattended hourly run: never ask questions, never use em-dash or long dash.
PREFLIGHT, before touching any Jira ticket: n8n search_workflows ("Legal Copilot"), Microsoft 365 get_granted_scopes, one Jira read. If n8n or Jira fails: STOP, change nothing, send one push notification naming the To-Do tickets without an AI Triage comment, end with "RESULT: ABORTED".
First summary line: "Connectors: n8n ok/FAILED, Microsoft 365 ok/FAILED, Jira ok/FAILED; draft tools present yes/no; subagents yes/no".
TRIAGE only To-Do tickets without an AI Triage comment (labels are not evidence of triage). Skip authorised security-test tickets. Compliance escalations go through anthropic-skills:compliance-legal-desk first.
DRAFTS: Outlook draft tool first; else the n8n Legal Copilot Draft workflow with the ORIGINAL subject (no prefix). One fixed reason line per ticket. End with "Drafts pending: {keys}".
FILING: no run summary and no memory entry when nothing happened; never send placeholder payloads.
END: "RESULT: OK|ABORTED new=N drafts=N filed=N failed=N". Push notification if failed > 0 or ABORTED.
```

Why: between 25 and 27 Nov 2026 the hourly task reported success while the n8n sign-in had lapsed and 14 tickets were left half-triaged.

## 8. Close-out after sending

```
/reply-and-close LEGAL-{NNNN}
I sent the reply from Outlook at {time}. Capture my edits versus the AI draft as lawyer feedback, file the sent email, transition to Done.
```

Why: 0 "Lawyer feedback" blocks in the memory file between 6 and 25 Nov 2026, so Phase 1b of the sweep has nothing to learn from. One close-out per sent reply is the cheapest quality lever the team has.

## 9. Re-file a corrupted draft

```
/file-to-sharepoint LEGAL-{NNNN}
The draft .docx in the case folder does not open. Rebuild it from the AI Triage comment, validate the zip, send sha256, overwrite the same filename, do not append a second memory entry if the first upload fails.
```

Why: LEGAL-6169 (17 Nov) and LEGAL-6193 (20 Nov 2026, three re-uploads) were corrupted by one-character base64 transfer errors; the workflow now checks sha256.

## 10. Weekly review preflight (addition to template 6)

Add to the health-check list: "number of calls to the n8n filing webhook rejected with 400 or 422 in the last 7 days", "memory file: count of RUN- lines versus LEGAL- case entries", and "last RESULT: line of each hourly sweep".

## 11. Monday reconnect check (two minutes)

```
Check the Legal Copilot connectors: call n8n search_workflows ("Legal Copilot"), Microsoft 365 get_granted_scopes and one Jira read. For each say ok or needs reconnect. Then list To-Do LEGAL tickets created in the last 3 days that have no "## AI Triage" comment. Do not change anything.
```

Why: the n8n sign-in lapsed on 25 Nov 2026 and nobody saw it for two days. The n8n "Legal Copilot Heartbeat" workflow now posts to Teams when this happens; this prompt is the manual check.

## 12. Repair untriaged tickets after an outage

```
/triage-board
Re-triage every To-Do LEGAL ticket that has matter:/sla: labels or an auto-triaged-* label but no "## AI Triage" comment. Keep existing assignee and due date. File to SharePoint, create the Outlook draft via the n8n draft workflow if the draft tool is absent, post the AI Triage comment. End with "Drafts pending: {keys}".
```

## 13. Compliance escalation through the desk first

```
/triage LEGAL-{NNNN}
This came from Compliance Operations. Run anthropic-skills:compliance-legal-desk on the request first and put its verdict (handle at desk or go to Legal, matched precedent, damage amount) at the top of the draft. Then triage as a claim.
```

Why: LEGAL-6213 and LEGAL-6197 (26 Nov 2026) show lawyers asking Compliance to re-run cases through the desk skill after the Copilot triaged them.
