# smart-content

Production n8n setup for AI-driven email planning and content generation using Google Sheets as the control/UI layer.

## Included Workflows

- `workflows/local_5679_kali_a/personal/AI Email Production - Pro Sheet.json`
- `workflows/local_5679_kali_a/personal/Smart Content Calendar Orchestration Workflow.json`

## High-Level Architecture

```mermaid
flowchart TD
    A[CONTROL_PANEL sheet] --> B[Trigger / Poll]
    B --> C[Eligibility filters]
    C --> D1[Agent 1: Calendar]
    C --> D2[Agent 2: Brief]
    C --> D3[Agent 3: Copy]
    C --> D4[Regen Agent]
    D1 --> E[CONTENT_CALENDAR append/update]
    D2 --> E
    D3 --> E
    D4 --> E
    D1 --> F[LOGS append]
    D2 --> F
    D3 --> F
    D4 --> F
```

## Workflow 1: AI Email Production - Pro Sheet

Purpose: deterministic multi-agent pipeline with strict field mapping and lock-safe updates.

1. Trigger stage  
`Google Sheets Trigger` or `Execute Workflow Trigger` starts processing.
2. Read stage  
Reads `CONTROL_PANEL` and `CONTENT_CALENDAR` with explicit column mapping.
3. Candidate selection (efficiency guard)  
`Select Agent1/2/3/Regen Candidate` processes only one eligible row each cycle to prevent overload and duplicate runs.
4. Agent 1 (Calendar)  
Generates structured monthly campaign rows and writes them to `CONTENT_CALENDAR`.
5. Agent 2 (Brief)  
Creates brief fields only when `brief_status = pending` and calendar is generated.
6. Human approval gate  
Operator changes `brief_status` to `approved` in sheet.
7. Agent 3 (Copy)  
Generates subject, preview, body sections, and CTA only for approved/unlocked rows.
8. Section regeneration  
If `regen_status = requested`, only the selected section is regenerated.
9. Logging and failure handling  
All major operations append entries to `LOGS`; failures set `execution_status = failed` with `error_message`.

## Workflow 2: Smart Content Calendar Orchestration Workflow

Purpose: lightweight orchestrator for useful content rows, not noisy sheet writes.

1. Pull control rows from sheet.
2. `Pick Pending Control Row` chooses one pending job.
3. AI planner node generates structured plan JSON.
4. Parser/code nodes normalize and validate model output.
5. Route by content format (`Switch By Format`).
6. Generate final items (loop for non-video paths).
7. Append clean output rows to `CONTENT_CALENDAR`.
8. Write operational logs to `LOGS`.

## Why this is efficient

- One eligible row per stage per cycle (prevents runaway executions).
- Strict structured outputs (JSON parse + fallback paths).
- No hidden context passing between nodes.
- Lock-aware updates (`locked = TRUE` blocks writes).
- Minimal real-data writes only for actionable rows.

## Run and Test (Local n8n on port 5679)

1. Start n8n on `http://localhost:5679`.
2. Import both workflow JSON files above.
3. Confirm credentials:
   - Google Sheets OAuth2 / Trigger credentials
   - AI model credentials in use
   - For HTTP model calls, replace `Authorization: Bearer TOKEN` with an n8n credential or env var expression
4. In sheet `CONTROL_PANEL`, create one test row with:
   - `action = generate_calendar`
   - `status = pending`
   - valid `client_id` and `month`
5. Execute workflow manually once, then check:
   - `CONTENT_CALENDAR` has generated rows
   - `LOGS` has success/failure entries
6. Approve one brief (`brief_status = approved`) and run again to generate copy.

## Codespaces Quick Start

1. Open repository on GitHub.
2. Click **Code** -> **Codespaces** -> **Create codespace on main**.
3. In terminal:
   - `ls`
   - `git status`
4. Edit workflows/README, commit, push.

## Collaborators

On GitHub repo page: **Settings** -> **Collaborators** -> **Add people** using username or email.
