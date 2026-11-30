---
name: sharepoint-filer
description: File triage outputs (drafts, attachments, sent emails, comment threads) directly into SharePoint by calling the team's n8n "Legal Copilot" workflow. The workflow creates the case folder, uploads every document, and appends an entry to the shared memory file at `myPOS Legal/Claude skills memory/Copilot/_knowledge/legal_copilot_memory.md`. Returns the SharePoint URL of every uploaded file plus the memory-file URL so callers can cite them in Jira and chat. Replaces the old local-Desktop-mirroring flow -- no manual drag-and-drop required.
---

# SharePoint filer (n8n-backed)

Push every triage output to SharePoint in one round trip by calling the team's n8n `Legal Copilot` workflow. The workflow creates the case subfolder, uploads each document, downloads-appends-uploads the shared memory file, and returns a JSON summary with the live SharePoint URL of every uploaded file.

> **Why n8n:** the Microsoft 365 connector now exposes `sharepoint_upload_file` and `sharepoint_create_folder`, but the Copilot still files only through the n8n workflow: it owns the folder layout, the memory file and the audit trail, and the plugin hook allow-list (`hooks/hooks.json`) does not include the direct write tools. Never call them. The n8n workflow authenticates via a service-account OAuth credential and uses the SharePoint REST API directly, which is reliable. The workflow is the single source of truth for "where do legal triage outputs end up." When this skill calls the workflow, it does **not** need to know SharePoint paths, folder IDs, or auth -- the workflow owns all of that.

## The n8n workflow

| Property | Value |
|---|---|
| Name | `Legal Copilot` |
| Workflow ID | `VAKq9Bra0RA0SdCO` |
| Production webhook | `https://myposai.app.n8n.cloud/webhook/legal-copilot-filing` |
| Method | `POST` |
| Available in MCP | yes -- callable via the n8n `execute_workflow` tool |
| What it does | Creates `/sites/legal/Shared Documents/myPOS Legal/Claude skills memory/Copilot/{case_folder}/{case_id}/`, uploads each document, downloads the memory file, appends a markdown entry, re-uploads it, returns a JSON summary |
| Memory file location | `myPOS Legal/Claude skills memory/Copilot/_knowledge/legal_copilot_memory.md` |
| SharePoint root | `https://mypos0.sharepoint.com/sites/legal/Shared Documents/myPOS Legal/Claude skills memory/Copilot/` |

> The base path is `myPOS Legal/` -- the shared Legal team library at `/sites/legal/Shared Documents/myPOS Legal/Claude skills memory/Copilot`. Confirmed against the live workflow's `Prepare State` node. An older copy exists under `myPOS Legal 1/` (reachable only by the workflow owner, not the wider team) -- never read or cite it.

## Inputs

The caller (`/triage`, `/file-to-sharepoint`, `/reply-and-close`, `/triage-board`, `/triage-inbox`) provides:

| Input | Required | Description |
|---|---|---|
| `ticket_key` | yes | Jira key (e.g., `LEGAL-4321`). Becomes `case_id` in the n8n payload. |
| `ticket_summary` | yes | Ticket title. Used in filenames and as part of the memory entry. |
| `matter_type` | yes | One of the 10 matter types (NDA, contract review, regulatory question, corporate change, project, KYC support, GTCs, materials review, claims, inspection support). Maps to the matter-type folder name. |
| `documents` | yes* | Binary/base64 documents. List of `{filename, content_base64, mime_type}` (IANA type, e.g. `application/vnd.openxmlformats-officedocument.wordprocessingml.document`, `application/pdf`, `text/html`). This is the literal shape the n8n workflow expects. At least one of `documents`, `text_documents`, or `documents_from_jira` is required. |
| `text_documents` | optional | Plain-text/markdown/html bodies. List of `{filename, content_text, mime_type}`. The workflow base64-encodes these server-side and accepts either `content_text` or `content` as the field name. |
| `documents_from_jira` | optional | Attachments the workflow fetches server-side. List of `{filename, jira_attachment_url, mime_type}`. Only for attachments over 6 MB raw (see Step 3, item 4): the n8n SSRF guard blocks most Jira attachment fetches, and a blocked fetch is reported as `fetch_failed`, not filed. |
| `review_findings` | optional | Devil's advocate findings. Embedded as anchored Word comments inside the draft `.docx` BEFORE base64-encoding. List of `{severity, location, issue, suggested_edit}`. |
| `counterparty` | optional | If known, used in filenames; otherwise derived from the ticket. |
| `memory_notes` | optional | Free-text notes the caller wants appended to the shared memory file. The skill builds the final `memory_instructions` markdown block from these + the structured triage metadata. |
| `triage_metadata` | optional | Dict with priority, SLA, jurisdictions, risk flags, devil's-advocate verdict. Folded into `memory_instructions`. |

## Output

Returns:

| Field | Description |
|---|---|
| `success` | Boolean. True when every document upload succeeded AND the memory-file write succeeded. |
| `case_folder` | The matter-type folder path the workflow used (e.g., `NDAs`). |
| `case_id` | The ticket key (echo). |
| `sharepoint_folder_url` | The SharePoint URL of the case folder (browser-friendly). |
| `documents_filed` | List of `{filename, sharepoint_url, status}` for each uploaded file. |
| `memory_file_url` | The SharePoint URL of the shared memory file. |
| `memory_file_updated` | Boolean. True when the workflow successfully re-uploaded the memory file. |
| `attachments_not_filed` | List of `{filename, reason}` for attachments skipped as signature / inline images, too large to inline, or `fetch_failed` in the workflow. Callers print it as `Attachments not filed: ...` in the Jira comment. Empty list when everything was filed. |
| `chat_summary` | A multi-line string ready to print to chat (and to embed in the Jira comment) summarising what was filed and where. |
| `error` | When `success: false`, a short machine-readable error code (e.g., `document_too_large_to_inline`, `workflow_http_error`, `workflow_rejected_payload`, `sharepoint_upload_failed`, `connector_unavailable`). |

---

## Step 1: Resolve the matter-folder name

Map the input `matter_type` to one of the 10 top-level folder names:

| Matter type | `case_folder` value |
|---|---|
| NDA | `NDAs` |
| Contract review | `Contract Reviews` |
| Regulatory question | `Regulatory Questions` |
| Corporate change | `Corporate Changes` |
| Project | `Projects` |
| KYC support | `KYC Support` |
| GTCs | `GTCs` |
| Materials review | `Materials Reviews` |
| Claims | `Claims` |
| Inspection support | `Inspection Support` |

The team can override these in `knowledge/sharepoint-map.md`. If the file has a non-default mapping for this matter type, use that instead.

`case_folder` is the **matter-type folder name only**. Do NOT include the ticket key -- the workflow concatenates it. Passing `Claims/LEGAL-4912` produces `.../Claims/LEGAL-4912/LEGAL-4912/` (confirmed in execution 6727 on 2026-05-27).

The workflow builds the final SharePoint path as `myPOS Legal/Claude skills memory/Copilot/{case_folder}/{case_id}/`. This skill does NOT need to know the SharePoint base URL -- the workflow owns it.

---

## Step 2: Compute filenames

Filenames follow the team convention:

```
{TICKET-KEY}_{counterparty-or-tag}_{YYYY-MM-DD}_{role-marker}.{ext}
```

| Variable | How to derive |
|---|---|
| `TICKET-KEY` | Input `ticket_key` |
| `counterparty-or-tag` | Input `counterparty` if provided. Otherwise extract a 2-3 word slug from the ticket summary (capitalise, no spaces). |
| `YYYY-MM-DD` | Today's date (lawyer's local date). |
| `role-marker` | Per the table below. |
| `ext` | Per the role. |

| Role | Marker | Extension | Example |
|---|---|---|---|
| draft | `v{N}` | `.docx` | `LEGAL-4321_AcmeCorp_2026-04-27_v1.docx` |
| attachment | `attachment_{original-stem}` | original | `LEGAL-4321_AcmeCorp_2026-04-27_attachment_NDA-Acme.pdf` |
| final_email | `final` | `.html` (rendered headers + body; raw `.eml` MIME is not retrievable through the connector) | `LEGAL-4321_AcmeCorp_2026-04-27_final.html` |
| comments | `comments` | `.docx` | `LEGAL-4321_AcmeCorp_2026-04-27_comments.docx` |

**Versioning for drafts:** the workflow uploads with `overwrite=true`, so the skill is responsible for picking the right `v{N}`. Before calling the workflow, check for existing files: `sharepoint_search` with the ticket key as query, scoped by `folderName: {case_id}` (read-only, reliable). Pick the next free `v{N}`. If the search fails or is inconclusive, default to `v1` and surface a warning in `chat_summary`.

**Attachment collisions:** if two attachments share an original-stem in the same call, append a counter: `attachment_NDA-Acme.pdf` -> `attachment_NDA-Acme-2.pdf`.

---

## Step 3: Build each document

For each file in the input list:

1. **draft** -- convert to `.docx` (use the `docx` skill so the output is a real Word document). If `review_findings` is non-empty, embed each finding as a Word comment anchored to the `location` text range. Comment author = `Devil's advocate review`. Comment body =
   ```
   [{severity}] {issue}
   Suggested edit: {suggested_edit}
   ```
   If `location` cannot be matched, attach to the first paragraph and prefix the body with `(general)`. Add a final summary comment on the document title with the verdict line: `Devil's advocate verdict: {approve | revise | escalate} -- {N} blockers, {M} concerns, {K} nits`.

2. **comments** -- render the Jira comment thread as a `.docx` (one heading per comment, author + timestamp as a sub-heading, body as paragraphs). Never `.md`.

3. **final_email** -- locate the sent message via `outlook_email_search` (folder `Sent Items`), then `read_resource` for the full content. Render headers (from/to/cc/date/subject) plus the body as a single `.html` string and send it in `text_documents` (`{filename, content_text, mime_type: "text/html"}`), no base64 needed. Raw `.eml` MIME is NOT retrievable through the connector -- do not pretend otherwise.

4. **attachment** --
   - **Skip** e-mail signature and inline images, by type only: filenames matching `image\d*\.(png|jpg|jpeg|gif)` (e.g. `image001.png`), or an image file (`.png`, `.jpg`, `.jpeg`, `.gif`, or MIME `image/*`) smaller than 20 KB. **Never skip a non-image file because of its size**: a short `.docx` or `.pdf` is often under 20 KB and is a real document. Add each skipped image to `attachments_not_filed` with reason `signature/inline image`.
   - **Up to 6 MB (raw bytes):** download the attachment (Atlassian connector) and send it in `documents` as base64, like the draft. Base64 adds about a third, which keeps the encoded document under the workflow's ~8 MB limit.
   - **Over 6 MB:** put it in `documents_from_jira` as `{filename, jira_attachment_url, mime_type}`. Expect the workflow to report it as `fetch_failed`: n8n Cloud's SSRF guard blocks Jira attachment hosts (executions 25235 and 26726, 12 and 14 Oct 2026). Since 27 Oct 2026 a blocked fetch no longer aborts the filing (`docs/n8n-legal-copilot-workflow.md`).
   - **Document cap:** the workflow accepts at most 10 documents per call (`documents`, `text_documents` and `documents_from_jira` together). Order them draft first, then `final_email` / `comments`, then attachments smallest first. Anything beyond the tenth goes to `attachments_not_filed` with reason `over the 10-document limit; file with /file-to-sharepoint`. Never split one filing into two calls: each call appends a memory entry.
   - If an attachment cannot be downloaded, add it to `attachments_not_filed` with the reason and carry on. **A failed attachment must never stop the filing of the draft `.docx`.**

5. For the draft and comments `.docx`: read the resulting bytes from disk, base64-encode, and pair with the IANA `mime_type` in `documents`.

6. **Validate every `.docx` before encoding.** In the sandbox run:
   ```bash
   python3 -c "import zipfile,sys; z=zipfile.ZipFile(sys.argv[1]); assert 'word/document.xml' in z.namelist(); assert z.testzip() is None; print('ok')" "{path}"
   ```
   If it fails, rebuild the file once. If it fails again, return `success: false`, `error: "docx_invalid"`. Never upload a `.docx` that fails this check (corrupt drafts were filed with status `success` on 4 Sep 2026, executions 13321/13322, and 24 Sep 2026, executions 14897/14905/14914). The workflow also rejects any `.docx` without a ZIP header (HTTP 422), but catch it here first.
   If no sandbox shell is available (seen 15 Sep 2026), do NOT hand-assemble base64 for a `.docx`. File the draft as `text_documents` with filename `..._v{N}.md`, `mime_type: text/markdown`, and say so in `chat_summary`.
   After the zip check, compute `sha256` of the file bytes in the same sandbox run (`python3 -c "import hashlib,sys; print(hashlib.sha256(open(sys.argv[1],'rb').read()).hexdigest())" "{path}"`) and send it as `sha256` on the document object. The workflow rejects the upload with `docx_checksum_mismatch` when the bytes it received differ (one-character base64 transcription errors corrupted LEGAL-6169 on 17 Nov and LEGAL-6193 three times on 20 Nov 2026) and with `docx_too_small` when a `.docx` decodes to under 6 KB. Keep draft `.docx` files small: no embedded fonts, no images, no page-size tables of comments; a draft over 60 KB raw should be rebuilt before encoding.

7. **Never send a placeholder call.** Before `execute_workflow`: the draft `.docx` decodes to at least 6 KB; `memory_instructions` is at least 40 characters and describes the case, never "x", "IGNORE" or "test"; `documents` holds the validated file, not a receipt. One call per ticket per run. If the call fails, fix the payload and retry once; do not send a second, different payload to "test" the workflow, because every accepted call appends an entry to the shared memory file that all later runs read (LEGAL-6201, 24 Nov 2026, executions 54170 and 54200 left two junk entries).

> The real document bytes MUST go into `content_base64`. Substituting a `.txt` "receipt" describing the document is a hard violation of the rules below -- see "Hard rules" at the bottom of this file.

---

## Step 4: Build `memory_instructions`

The shared memory file lives at `myPOS Legal/Claude skills memory/Copilot/_knowledge/legal_copilot_memory.md`. The workflow appends the `memory_instructions` string to it under a new `## Case: {case_id}` heading (the workflow adds the heading and timestamp).

**`memory_instructions` must be a plain markdown STRING** -- never a JSON object like `{"append": ...}` (two such objects were pasted verbatim into the memory file on 2026-05-27).

The skill builds the markdown body using the triage metadata + the caller's `memory_notes`:

```markdown
**Matter type:** {matter_type}
**Priority:** {triage_metadata.priority} | **SLA:** {triage_metadata.sla_days}d
**Jurisdictions:** {triage_metadata.jurisdictions or "unspecified"}
**Skill used:** {triage_metadata.legal_triage_skill}
**Devil's advocate verdict:** {triage_metadata.da_verdict}
{if triage_metadata.risk_flags: "**Risk flags:** {flags}"}
{if triage_metadata.human_review_required: "**Lawyer review required before send.**"}

{caller's memory_notes -- typically: action taken, lawyer feedback summary, processed_message_id lines, any pattern updates}
```

If `memory_notes` is empty and `triage_metadata` is empty, the body is just `Filed by Legal Copilot.` -- the workflow still appends a timestamped entry so the audit trail is complete.

---

## Step 5: Call the n8n workflow

Use the n8n MCP `execute_workflow` tool. **This is the ONLY transport.** Do NOT fall back to `curl` against the webhook -- the sandbox egress proxy blocks it (403 on CONNECT, observed 2026-06-02); the curl path can never work from a Cowork session. If the n8n MCP is unavailable in the session, or the call is refused (sign-in expired) or times out, return `success: false` with `error: "connector_unavailable"` and `reason` set to the exact error, and stop. This is a transport failure, not a workflow error: the caller posts the AI Triage comment with a `Filing: FAILED` line instead of halting silently (see `/triage` Step 8).

**Payload shape.** Allowed body keys: `case_id`, `case_folder`, `documents`, `text_documents`, `documents_from_jira`, `memory_instructions`. Allowed per-document keys: `filename`, `content_base64`, `mime_type`, `sha256` (optional, hex). Max 10 documents in total per call; each document max ~8 MB once base64-encoded (about 6 MB of raw bytes).

```json
{
  "type": "webhook",
  "webhookData": {
    "method": "POST",
    "body": {
      "case_id": "LEGAL-4321",
      "case_folder": "NDAs",
      "documents": [
        {
          "filename": "LEGAL-4321_AcmeCorp_2026-04-27_v1.docx",
          "content_base64": "<base64 string>",
          "mime_type": "application/vnd.openxmlformats-officedocument.wordprocessingml.document"
        },
        {
          "filename": "LEGAL-4321_AcmeCorp_2026-04-27_attachment_NDA-Acme.pdf",
          "content_base64": "<base64 string>",
          "mime_type": "application/pdf"
        }
      ],
      "text_documents": [
        {
          "filename": "LEGAL-4321_AcmeCorp_2026-04-27_final.html",
          "content_text": "<html>...</html>",
          "mime_type": "text/html"
        }
      ],
      "documents_from_jira": [
        {
          "filename": "LEGAL-4321_AcmeCorp_2026-04-27_attachment_NDA-Acme.pdf",
          "jira_attachment_url": "https://myposgroup.atlassian.net/rest/api/3/attachment/content/12345",
          "mime_type": "application/pdf"
        }
      ],
      "memory_instructions": "**Matter type:** NDA\n**Priority:** Medium | **SLA:** 5d\n..."
    }
  }
}
```

Call:

```
execute_workflow(
  workflowId = "VAKq9Bra0RA0SdCO",
  executionMode = "production",
  inputs = <payload above>
)
```

Wait for the response. Production runs respond synchronously through the workflow's `Respond to Webhook` node.

> `text_documents` and `documents_from_jira` are live (workflow `Resume State` node, verified 2 Oct 2026). Send attachments up to 6 MB raw inline in `documents`, as the PDF in the example above shows. `documents_from_jira` is only for attachments over 6 MB, and the n8n SSRF guard usually blocks those fetches (Step 3, item 4).

### Known-good caller pattern

```python
import base64

with open(docx_path, "rb") as f:
    b64 = base64.b64encode(f.read()).decode("ascii")

payload = {
    "type": "webhook",
    "webhookData": {
        "method": "POST",
        "body": {
            "case_id": ticket_key,                       # "LEGAL-5261"
            "case_folder": matter_folder,                # "Regulatory Questions" -- NO ticket suffix
            "documents": [{
                "filename": filename,                    # team naming convention
                "content_base64": b64,                   # the REAL bytes, base64-encoded
                "mime_type": mime_type
            }],
            "memory_instructions": memory_md             # markdown STRING from Step 4
        }
    }
}
# Then: execute_workflow(workflowId="VAKq9Bra0RA0SdCO",
#                        executionMode="production",
#                        inputs=payload)
```

---

## Step 6: Parse the response

The workflow returns:

```json
{
  "success": true,
  "case_id": "LEGAL-4321",
  "message": "Case LEGAL-4321 filed successfully...",
  "documents_filed": [
    { "filename": "...", "sharepoint_url": "https://mypos0.sharepoint.com/...", "status": "success" }
  ],
  "memory_file_updated": true,
  "memory_file_path": "myPOS Legal/Claude skills memory/Copilot/_knowledge/legal_copilot_memory.md"
}
```

Check `documents_filed[].status` individually: `success_but_empty` (length 0) counts as a FAILURE for that document -- treat the call as `success: false` and say which file uploaded empty.

`fetch_failed` (a `documents_from_jira` attachment the workflow could not download) is NOT a failure of the call. Add it to `attachments_not_filed` with the workflow's `reason` and keep `success` as it is for the other documents.

**Empty case folder check.** If the response files 0 documents although the call sent at least one (`documents_filed` empty, or every entry failed), say so in `chat_summary` and retry once with `documents` only: drop `documents_from_jira`, keep the draft and the inline attachments. The empty `LEGAL-5886` and `LEGAL-5915` folders of 12 and 14 Oct 2026 came from runs that aborted on a Jira attachment fetch. If the retry also files nothing, return `success: false`.

Build the skill's return object from this:

```json
{
  "success": true,
  "case_folder": "NDAs",
  "case_id": "LEGAL-4321",
  "sharepoint_folder_url": "https://mypos0.sharepoint.com/sites/legal/Shared Documents/myPOS Legal/Claude skills memory/Copilot/NDAs/LEGAL-4321/",
  "documents_filed": ["...passthrough..."],
  "memory_file_url": "https://mypos0.sharepoint.com/sites/legal/Shared Documents/myPOS Legal/Claude skills memory/Copilot/_knowledge/legal_copilot_memory.md",
  "memory_file_updated": true,
  "attachments_not_filed": [{"filename": "image001.png", "reason": "signature/inline image"}],
  "chat_summary": "<the workflow's `message` field, lightly reformatted>"
}
```

If the workflow returns `success: false` OR HTTP non-200 (HTTP 422 with `{success:false, error}` means the workflow rejected the payload in validation: missing/invalid `case_folder`, invalid `.docx`, too many documents; HTTP 502 with `error: sharepoint_upload_failed` means a document upload failed after the workflow's 3 retries, `filename` names it, and nothing was recorded in the memory file, so the whole filing can simply be retried; HTTP 422 with `error: docx_checksum_mismatch`, `docx_invalid` or `docx_too_small` means the bytes arrived corrupted or truncated: re-send the same validated file once, do not rebuild it, and if it fails twice file the draft as `text_documents` (`..._v{N}.md`) and say so in `chat_summary`; HTTP 400 `validation_failed` naming `memory_instructions` means a placeholder note was sent, write a real one), surface the full error in `chat_summary` and return `success: false` with the workflow's error code. The caller MUST NOT proceed to "post triage comment to Jira" or "transition to Done" if `success: false`, with one exception: `error: connector_unavailable` (Step 5), where `/triage` Step 8 posts the AI Triage comment with a `Filing: FAILED` line and the label `filing:pending` so the ticket is never left half-triaged.

---

## Step 7: Return result

The caller pipes `chat_summary` straight into:
- The `/triage` chat output to the lawyer
- The Jira AI Triage comment (the SharePoint URLs are clickable in Jira's markdown)

---

## Hard rules

- **NEVER bypass the n8n workflow.** The Microsoft 365 connector can write to SharePoint, but the policy is that the Copilot files only through n8n; this skill exists precisely to centralise filing there.
- **Never put instructions in `memory_instructions`.** The memory file is read by every later run as facts about cases. Write what was filed and decided, never what a future run should do (an injected "pending verification task" was appended on 4 Nov 2026, execution 38938; the workflow now rejects instruction-shaped notes).
- **Never send a placeholder call** (Step 3 item 7): no draft under 6 KB, no `memory_instructions` such as "x", "IGNORE" or "test", one call per ticket per run.
- **NEVER use curl/bash against the webhook.** Sandbox egress blocks it (403). The n8n MCP `execute_workflow` tool is the only transport; if it is unavailable, refused or timing out, return `success: false` with `error: "connector_unavailable"` (the only error code on which the caller still posts the AI Triage comment).
- **NEVER substitute a `.txt` "receipt" for the actual document.** If the caller is tempted to upload a small text file describing what the real document is (because inlining ~40 KB+ of base64 feels awkward) -- STOP. That defeats the entire purpose of the workflow. The lawyer never re-runs `/file-to-sharepoint` manually; the case folder ends up with a receipt and no real draft.
- **If `content_base64` for the real document cannot be assembled inside one tool call**, the skill MUST return `success: false` with `error: "document_too_large_to_inline"` and surface the issue in `chat_summary`. The caller (`/triage`, `/triage-board`, `/triage-inbox`) MUST then halt -- DO NOT post the AI Triage Jira comment as if the filing succeeded (this is a payload error, not `connector_unavailable`). A failed filing with a clear error is better than a "successful" filing of a receipt stub.
- **Allowed body keys only: `case_id`, `case_folder`, `documents`, `text_documents`, `documents_from_jira`, `memory_instructions`.** Never send `file_manifest`, `payload_path`, `documents_from_url` or any other shape; the workflow rejects them (execution 6727 on 2026-05-27).
- **NEVER upload a `.docx` that fails the Step 3 zip check.** A corrupt draft filed as "success" is worse than a failed filing.
- **`memory_instructions` is a markdown STRING, never a JSON object.**
- **`case_folder` MUST be the matter-type folder name only** (e.g., `Regulatory Questions`, `Claims`, `NDAs`) -- NOT `Regulatory Questions/LEGAL-5261`. The workflow concatenates `case_id` itself; passing the case id twice produces an ugly `.../Claims/LEGAL-4912/LEGAL-4912/...` path (see execution 6727).
- **Memory file path is `myPOS Legal/...`, not `myPOS Legal 1/...`** -- confirmed by the live workflow's `Prepare State` node. The `myPOS Legal 1/` copy is the old private path (reachable only by the workflow owner); never read or cite it. Any documentation referencing the old private path is stale.
- **NEVER let an attachment stop the draft from being filed.** Skip signature / inline images (image files only, never a non-image on size), inline real attachments up to 6 MB raw, report everything not filed in `attachments_not_filed`.
- **Treat `success_but_empty` uploads as failures** for the affected document (that is how the 12-byte and 13-byte stubs of 2026-05-27 and 2026-06-03 slipped through).
