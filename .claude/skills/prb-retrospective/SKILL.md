---
skill: prb-retrospective
description: Populate three analytical sections of a G2G PRB retrospective Google Doc (5 Whys, Root Causes, and Corrective Actions and Remediations) for a given GUS Incident Case number. Reads the incident's Slack channel and GUS PRB record, then writes directly into the Doc. Use to fill out, draft, or complete a PRB retro, post-incident review, or RCA.
triggers:
  - fill out PRB
  - populate retrospective
  - write PRB doc
  - complete incident review
  - five whys
  - root cause analysis
  - corrective actions
---

# PRB Retrospective Skill

Use this skill to populate three analytical sections of a G2G PRB retrospective Google Doc (**5 Whys**, **Root Causes**, **Corrective Actions and Remediations (CARs)**) for a given GUS Incident Case number.

## Input

- **GUS Incident Case number**, digits only (e.g. `90704682`).
- If not provided: stop and ask. Do not guess.

## Artifacts

- **GUS Case** (`Case`, record type `Incident`): `CaseNumber` is digits only.
- **GUS PRB** (`SM_Problem__c`, e.g. `PRB-0030935`): linked via `Initial_Incident__c`.
- **Slack channel** (`#icc-<CaseNumber>`): often archived by retro time.
- **Google Doc**: URL stored in `SM_Problem__c.RCA_URL__c` (label "Internal RCA URL").

## Constraints

- **Never edit GUS-master tables.** Overview Table (rows 1–9), Timeline, INC/PRB Metrics (TTx). These sync GUS → Doc, so edits are overwritten or wrongly pushed back into GUS.
- **Never write to chip cells.** `Priority`, `Root Cause Theme`, and `ACF` are smart-chip dropdowns. They are opaque to every doc-reading tool, and plain-text writes do not produce a valid selection. Leave them empty and suggest options in the step 8 summary.
- **Never alter section headers or table column layouts.** G2G parses by header text and table shape, so any structural change breaks sync.
- **Never overwrite a section that already has non-scaffold prose.** Surface the generated content in the step 8 summary.
- **Never fabricate `W-` numbers or open cross-team Work Items without agreement.** Leave `GUS WI` blank and surface in the summary.
- **G2G sync runs every 15–30 min.** Doc edits propagate to the GUS PRB record on the next cycle, not instantly.

**Chip options.** Default value is listed first. Tags like `<RCT1>` and `<ACF1>` are part of the option value.

| Chip | Options |
| ---- | ------- |
| **Root Cause Theme** | `<Choose RC Theme>`, `<RCT1> Automation Gap`, `<RCT2> User Triggered`, `<RCT3> Dependency Failure`, `<RCT4> Scalability Gap`, `<RCT5> Resiliency Gap`, `<RCT6> Other` |
| **ACF** | `<Choose ACF>`, `<ACF1> TTDetect`, `<ACF2> TTRestore`, `<ACF3> Change Mgmt`, `<ACF4> Testing`, `<ACF5> Configuration`, `<ACF6> Automation`, `<ACF7> Architecture`, `<ACF8> Other`, `ACF NA` |
| **Priority** | `<Choose Priority>`, `P0 Bug (7d)`, `P1 Bug (30d)`, `P2 Bug (90d)`, `P3/P4 Bug (180d)`, `No Work Item` |

## Prerequisites

| MCP | Used for |
| --- | -------- |
| **GUS** | Query `Case` and `SM_Problem__c`, retrieve `RCA_URL__c` |
| **Google Workspace** (`google-workspace-rw`) | Read and write the Google Doc |
| **Slack** | Read `#icc-<CaseNumber>` history and threads |

If any tool returns `PROVIDER_AUTH_REQUIRED`, 401, or "not connected", stop and ask the user to install or re-auth the missing MCP. Do not run auth commands yourself. On any other tool error (rate limit, connection failure, timeout, 5xx), wait briefly and retry once. If the retry also fails, tell the user the specific failure and stop.

## Workflow

### 1. Find the Case and PRB in GUS

```sql
-- Confirm the Case
SELECT Id, CaseNumber, Subject, Status, RecordType.DeveloperName
FROM Case WHERE CaseNumber = '<CaseNumber>' LIMIT 1

-- Find the linked PRB and its Doc URL
SELECT Id, Name, RCA_URL__c
FROM SM_Problem__c WHERE Initial_Incident__c = '<Case Id>' LIMIT 1
```

- Extract the Doc ID from `RCA_URL__c` (segment after `/document/d/`).
- If `RCA_URL__c` is empty, G2G is not enabled for this team. Tell the user and stop.

### 2. Read the Slack channel

Channel name is `#icc-<CaseNumber>`, digits only.

```text
slack_search_channels(query="icc-<CaseNumber>", include_archived=true)
slack_read_channel(channel_id=<id>)
slack_read_thread(channel_id=<id>, thread_ts=<ts>)  # for each turning point
```

- Turning points: alert, escalation, hypothesis, mitigation step, resolution. Diagnosis usually lives in thread replies.
- If `slack_search_channels` returns zero results, tell the user the channel was not found and stop.

Capture from the channel and threads:

- Timeline with timestamps (impact start, detection, escalation, mitigation, resolution).
- What alerted and who was paged.
- What was investigated and ruled out.
- The bridge's working root cause.
- The mitigation that resolved impact.

### 3. Read the existing Doc

```text
get_doc_as_markdown(document_id=<id>, include_comments=false)
inspect_doc_structure(document_id=<id>)                              # list tabs
inspect_doc_structure(document_id=<id>, detailed=true, tab_id=<id>)  # capture structure
debug_table_structure(document_id=<id>, table_index=<n>)             # per-cell insertion_index
```

Capture for the doc's tab:

- `tab_id`. Required by every write call.
- Table indices, column count, and column order for **Root Causes** and **CARs**.

Classify each target section by prose only (chips are opaque). Prose counts as **scaffold** if it is any of the following:

- A `{{placeholder}}` token (e.g. `{{root_cause}}`).
- A template phrase like `<insert problem statement here>`, `Detail the Root Cause here...`, `Include a one line description...`.
- Bare `Why?` lines with no answers beneath.
- A `Q:` / `A:` pair with both sides blank.

Then:

- **Empty or scaffold-only**: the skill fills the section, replacing scaffold rather than appending.
- **Filled** (any non-scaffold prose): the skill writes nothing. Surface the generated content in the step 8 summary.

### 4. Generate the 5 Whys

Produce **one independent chain per missed goal or distinct failure**. Never merge issues into one chain.

Problem statements come from:

- Primary customer impact (always).
- Each missed TTx goal (TTD, TTR, TTAssemble, TTDiagnose, TTMD, …).
- Any process or detection gap surfaced on the bridge.

Chain format:

```text
Problem Statement: [specific, with the number missed, e.g. "TTR was 1d 17h 22m vs 30-min goal"]
1. Why? [immediate trigger]
2. Why? [cause of step 1]
3. Why? [cause of step 2]
4. Why? [cause of step 3]
5. Why? [systemic or organizational cause where the chain ends]
```

Rules:

- **End each chain at a systemic cause, not a symptom.** Symptom = technical effect ("the disk filled up"). Systemic = process or organizational gap that allowed it ("no capacity-monitoring requirement at onboarding"). Use as many whys as needed. Usually 4–5 whys.
- **Source every step from channel evidence.** Prefix reasoned inferences with `(inferred)`.
- **Park unanswered questions** in the *Outstanding questions* sub-section as `Q: …` / `A:` pairs with `A:` blank.

If the bridge never settled on a root cause, build chains from the timeline alone, prefix uncertain steps with `(inferred)`, and note in the step 8 summary that the analysis is provisional.

### 5. Generate the Root Causes

Table columns: `Root Cause Summary` | `Root Cause Theme`.

- **Summary**: synthesize the terminal why of each chain into a concise paragraph. Distinguish the **proximate cause** (immediate trigger) from the **root cause** (systemic origin).
- **Theme**: chip cell. Leave empty and suggest the option in the step 8 summary.
- Every root cause from the 5 Whys appears as at least one row.

### 6. Generate the CARs

Table columns: `CAR` | `Team` | `Owner` | `Priority` | `GUS WI` | `ACF`. Every root cause needs at least one CAR. The skill writes `CAR`, `Team`, `Owner`, and `GUS WI`. The `Priority` and `ACF` chips are set by the user.

Pull candidate Work Items linked to the PRB:

```sql
SELECT Work__r.Name, Work__r.Subject__c, Work__r.Status__c, Contributing_Factor__r.Name
FROM SM_Problem_Work_Junction__c
WHERE Problem__c = '<PRB Id>'
ORDER BY CreatedDate
```

- Discard candidates whose subject matches `(INTERNAL) Investigation and Retro for Internal RCA for PRB-*`. These are auto-generated meta retro Work Items, not CARs.
- Match each generated CAR against the remaining candidates by `Subject__c`, using channel context (named scripts, components, mitigation steps) to disambiguate.

For each CAR:

- **High-confidence match**: fill `GUS WI` with `Work__r.Name`. If `Contributing_Factor__r.Name` is set on the junction, map it to an `ACF` chip option for the summary. Junction values use long names (e.g. `Time to Restore - TTR`). Chip options use the tagged short form (e.g. `<ACF2> TTRestore`).
- **Ambiguous or no match**: leave `GUS WI` blank. Fill the rest of the row except chip cells.

### 7. Write to the Doc

Pass `tab_id` (from step 3) on every `batch_update_doc` call. Skip chip cells. Touch only:

- **5 Whys**: for each scaffold paragraph (`Problem Statement #N`, bare `Why?`), use `replace_text` over the paragraph's range minus the trailing newline (`start_index, end_index - 1`). If the section is empty, use `insert_text` after the `5 Whys` heading instead.
- **Root Causes**: write each row's `Root Cause Summary` at the cell's `insertion_index` (from `debug_table_structure`). For scaffold prose, use `replace_text` over the prose range minus the trailing newline. For empty cells, use `insert_text` at the `insertion_index`.
- **CARs**: write each row's `CAR`, `Team`, `Owner`, and `GUS WI` cells the same way.

```text
insert_doc_elements(document_id, element_type="row", ...)  # add rows as needed
batch_update_doc(document_id, tab_id, requests=[...])      # write cell content
```

Rules to avoid index drift, boundary errors, and inherited styling:

- **Order operations highest index to lowest in every batch.** `batch_update_doc` does not auto-adjust indices, so an earlier operation at a low index will shift every later target.
- **For empty cells (content is just `\n`), use `insert_text` at the cell's `insertion_index`.** Do not use `replace_text` over the `\n`, and never combine an empty-cell insert with a same-batch operation at a lower index in the same row, since boundary inserts are ambiguous and the text can land in the previous cell.
- **Strip inherited italic.** Scaffold prose is often italicized, and replacement text inherits that styling. After each write into a previously italic range, add a `format_text` operation over the new text range with `italic: false`. Keep these `format_text` operations in the same batch, ordered with the same highest-to-lowest rule.
- **Add as many rows as your analysis requires.** Leave the template's trailing blank row alone (reserved for future human entries).
- **Avoid `find_and_replace_doc` on cell content.** Shared placeholder text makes replacements ambiguous.
- **On any write failure**, stop and report which sections did and did not get written. Never silently partial-write or retry blindly.

### 8. Verify and hand off

Re-read the Doc with `get_doc_as_markdown` and confirm:

- Three target sections populated, or Filled-section content left intact.
- No header renamed and no table column added or removed.
- Overview Table (rows 1–9), Timeline, and INC/PRB Metrics untouched.
- Each 5 Whys chain is one problem ending at a systemic cause.
- Each root cause row has `Root Cause Summary` filled.
- Each CAR row has `CAR`, `Team`, and `Owner` filled. `GUS WI` is filled where a confident match exists and blank otherwise.

Deliver the summary:

```text
Sections written: <list, or "none, section was already filled">
For any Filled section: <verbatim generated content for the user to merge by hand>

Chip suggestions (set these in the Doc by hand):
  Root Causes
    Row 1: Root Cause Theme = <option>
    Row 2: ...
  CARs
    Row 1: Priority = <option>, ACF = <option>
    Row 2: ...

CARs without a Work Item: <list with the action text, or "none">
Notes: <e.g. "analysis is provisional pending the retro meeting" if channel was thin>

Reminder: G2G sync runs every 15–30 min, so changes will appear in GUS on the next cycle.
```
