# RecallOps — Product Requirements, Technical Implementation Specification & Master Build Prompt

**Version:** 1.0  
**Prepared:** 31 December 2026  
**Purpose:** Give this complete document to GPT Astra (or another coding agent) so it can inspect a code repository and implement the RecallOps MVP end to end.

> **How to use this document:** Paste or upload this file to GPT Astra. Also give it access to the project repository. Tell it to follow the **Master Build Instructions** in Section 20. The specification is intentionally explicit about scope, data integrity, safety boundaries, and acceptance tests. The coding agent must inspect the repository and current official SDK documentation before coding; it must not invent undocumented Twilio APIs or fabricate successful integrations.

---

# 1. Product overview

## 1.1 Product name

**RecallOps — The AI Recall Coordination Platform**

## 1.2 One-line description

RecallOps is a voice-first AI operations platform that helps manufacturers coordinate product-recall execution across distributors, retailers, warehouses, and logistics partners. It contacts affected parties, collects structured inventory reports through natural conversations, verifies reports against shipment records, identifies discrepancies, manages follow-up tasks, coordinates approved collection requests, and gives the manufacturer an auditable view of the incident.

## 1.3 The problem

When a manufacturer recalls a product batch, sending an email or making a phone call is not enough. The manufacturer must know whether each affected business received the notice, stopped selling the affected batch, isolated remaining stock, reported accurate quantities, explained missing or transferred stock, and completed the required next action.

Today, much of this work is performed using spreadsheets, manual calls, emails, and repeated follow-ups. Information becomes fragmented, quantities can be inconsistent, and managers struggle to see which locations are genuinely complete and which still require investigation.

## 1.4 The solution

RecallOps acts as an AI incident coordinator. It does not merely announce a recall. It manages a controlled workflow:

1. A manufacturer creates a recall and records approved instructions.
2. The system imports the distribution manifest and identifies affected locations.
3. The system creates an outreach task for every affected location.
4. The AI calls the registered business contact and clearly identifies itself as an AI assistant.
5. It verifies the contact, communicates the manager-approved notice, asks structured questions, repeats important quantities for confirmation, and records responses.
6. Deterministic backend code reconciles reported inventory against shipment and transfer records.
7. The workflow engine creates targeted follow-up tasks for missing, inconsistent, or unverified information.
8. The AI contacts the right party again and asks context-specific questions.
9. Collection requests can be coordinated with retailers and transporters, but approval-sensitive actions remain under human control.
10. The manufacturer sees current status, call history, inventory accounting, evidence, unresolved exceptions, and an audit timeline.

## 1.5 Product principle

**Notify → Coordinate → Verify → Resolve.**

The primary product value is not the AI voice itself. It is the ability to move an incident forward using verified information and the correct next action.

---

# 2. Product goals, non-goals, and MVP scope

## 2.1 MVP goals

The MVP must demonstrate all of the following:

- A manufacturer user can create an incident for a product and batch.
- The user can import affected retailer records from a CSV file and preview validation errors before importing.
- The dashboard shows every affected outlet and its current workflow status.
- An authorized user can manually trigger an outbound call to a selected test outlet.
- The RecallOps voice agent can have a natural two-way conversation through Twilio Agent Connect and Conversation Relay, subject to account and regional telephony availability.
- The agent can collect a structured inventory report and ask for explicit confirmation before saving critical quantities.
- Backend code—not the LLM—reconciles the report against distribution quantities and transfer records.
- A discrepancy automatically creates a follow-up task with an explanation and a recommended next question.
- A user can trigger or simulate the next follow-up call.
- A manager can review call outcomes, reported quantities, discrepancy records, tasks, and audit events.
- The system never marks stock as physically recovered merely because a caller verbally says it is ready.

## 2.2 Explicitly out of scope for the MVP

Do not build these unless the core workflow is complete and tested:

- Full ERP, WMS, or retail POS integrations.
- A public logistics marketplace.
- Autonomous product-safety or regulatory decisions.
- Automatic product destruction or disposal authorization.
- Automatic release of quarantined stock for resale.
- Automatic customer/patient notification campaigns.
- Complex multi-agent swarms.
- Multi-country telephony routing.
- Advanced AI forecasting or route optimization.
- Production-grade regulatory certification claims.

## 2.3 Recommended demo scope

Use synthetic data for one fictional manufacturer, one active recall, one product batch, 10–15 affected outlets, 2 distributors, and 1–2 simulated transport partners. Use only phone numbers that the project team is permitted to call. If Indian PSTN outbound calling is unavailable or not compliant for the chosen account, provide a clearly labelled demo mode with a simulated call transcript; do not pretend a simulated call was live.

## 2.4 Definition of success

A judge should be able to see this sequence:

1. Create a recall.
2. Import outlets.
3. Start a call to a permitted test number.
4. Hear the agent identify itself and explain the recall.
5. Give the agent inventory numbers.
6. See the report saved and reconciled on the dashboard.
7. Give an intentionally incomplete or inconsistent answer in a second scenario.
8. See RecallOps identify the discrepancy and generate a specific follow-up task.
9. See the incident timeline update with actual call and task records.

---

# 3. Target users and permissions

Implement a simple role-based permission model. Every record must belong to a manufacturer/company tenant.

## 3.1 Roles

### Company Admin
- Manages company profile and users.
- Can create, edit, activate, pause, and close recall incidents.
- Can manage contact and telephony configuration.
- Can view all company incidents and audit records.

### Recall Manager
- Creates and manages recalls.
- Imports distribution manifests.
- Approves recall instructions and call scripts.
- Reviews discrepancies and escalations.
- Approves collection plans and any restricted workflow transition.

### Recall Operator
- Views assigned incidents and outlets.
- Starts permitted calls and follow-ups.
- Reviews call results and tasks.
- Cannot approve high-risk dispositions or close an incident unless permission is granted.

### External Contact (retailer/distributor/transporter)
- In MVP, external contacts do not need an authenticated dashboard login.
- They interact by phone and, where enabled, a short-lived secure evidence link.
- A caller's phone number alone is not sufficient proof of authority to disclose sensitive incident details.

## 3.2 Permission rules

- Users can access only records for their company tenant.
- Only an authorized manager can approve recall instructions.
- Only an authorized manager can approve a collection plan when the action has operational consequences.
- Only an authorized manager can close a recall.
- The AI agent has no independent manager role and must not bypass application permissions.
- External callers can only access information relevant to a verified business contact and current incident.

---

# 4. Core product workflows

## 4.1 Workflow A — Create recall incident

The manufacturer opens **Recalls → Create Recall** and enters:

- Recall title/reference.
- Product name and SKU.
- Batch/lot number.
- Manufacturing date (optional).
- Expiry date (optional).
- Recall reason/category.
- Severity/priority.
- Description of affected product.
- Approved instructions for retailers/distributors.
- Effective date/time and timezone.
- Manager who approved the instructions.
- Contact window and language preferences.
- Escalation contact.

The user must explicitly confirm that the instructions are approved before activating outreach.

A recall begins in `draft`. It becomes `active` only after approval and required data validation.

## 4.2 Workflow B — Import distribution manifest

Accept CSV with a documented template. Recommended columns:

- `external_outlet_code`
- `outlet_name`
- `outlet_type` (retailer, distributor, warehouse)
- `contact_name`
- `phone_e164`
- `email` (optional)
- `address_line`
- `city`
- `state`
- `country`
- `preferred_language`
- `product_sku`
- `batch_number`
- `shipped_quantity`
- `shipment_reference`
- `shipment_date`
- `parent_partner_code` (optional)
- `contact_consent_status` / `contact_basis` (where applicable)

Import must be a two-step process:

1. **Preview:** parse rows, normalize phone numbers, validate required fields, detect duplicates, and show row-level errors.
2. **Commit:** import only valid rows, with an explicit user confirmation. Invalid rows remain downloadable for correction.

Do not silently discard invalid rows. Do not create fake records to fill missing fields.

Each valid distribution row creates or links an outlet and creates a shipment record tied to the recall and batch.

## 4.3 Workflow C — Create outreach tasks

Once the recall is active and manifest import is complete:

- Create one outreach task per affected outlet.
- Do not call automatically until the manager starts the campaign or enables a clearly visible approved schedule.
- Each task includes recall ID, outlet ID, target phone, priority, attempt count, next eligible time, and a unique idempotency key.
- Apply the outlet's timezone and permitted contact hours.
- Respect do-not-call / opt-out status and contact-consent metadata.
- Prevent duplicate active tasks for the same outlet, recall, and task type.

## 4.4 Workflow D — Outbound voice call

The user clicks **Call Outlet** or **Start Outreach**. Backend validates that:

- Recall is active.
- Instructions have been approved.
- Outlet is affected by this recall.
- The contact is eligible to be called under the configured policy.
- Number is in E.164 format and supported by the configured provider.
- No active call exists for the same task.
- Call is inside the permitted calling window.
- Outbound calling is enabled in the environment.

The backend creates a call session first, then queues/initiates the call through the telephony adapter. The system must persist provider identifiers such as Twilio Call SID and TAC conversation ID when returned.

Do not block a web request while a call runs. The API should return a call/task identifier and the UI should poll or receive status updates.

## 4.5 Workflow E — Voice conversation

Conversation objective:

1. Identify the assistant as an AI assistant calling on behalf of the manufacturer.
2. Confirm that the person is an appropriate business contact. Avoid disclosing sensitive recall details until the required verification step passes.
3. Explain the approved product/batch recall notice in concise language.
4. Ask whether the outlet received the affected batch.
5. Retrieve shipped quantity from the backend; do not ask the caller to guess the shipment figure if the system already knows it.
6. Collect the current physical quantity at the outlet.
7. Ask about sold, damaged, transferred, returned, and other quantity movements as distinct categories.
8. Ask where transferred stock is now and create a linked location task if required.
9. Read the inventory figures back to the caller and ask them to confirm or correct them.
10. Ask whether all remaining affected stock has been separated from saleable stock / quarantined.
11. Record a verbal confirmation as a reported assertion, not as independently verified physical evidence.
12. If appropriate, explain the next approved step and offer a callback or secure evidence link.
13. Summarize what was recorded and what remains unresolved.
14. Close politely and persist the outcome.

The agent must not rush. It should ask one question at a time, handle corrections, and avoid making up information.

## 4.6 Workflow F — Inventory reconciliation

The backend owns all quantity arithmetic.

Use a consistent inventory accounting model. For each location and batch, distinguish:

- `opening_received_qty`: quantity delivered to this location through source shipments/transfers.
- `transfer_in_qty`: stock transferred into this location from another location.
- `transfer_out_qty`: stock transferred out to another known location.
- `sold_qty`: units sold/consumed before the stop instruction, when relevant.
- `returned_qty`: units physically returned to a distributor/manufacturer.
- `disposed_qty`: units disposed under an approved, evidenced disposition process (not merely claimed verbally).
- `physical_on_hand_qty`: total units physically present at this location, including damaged, segregated, and quarantined units.
- `damaged_on_hand_qty`: subset of physical stock reported as damaged.
- `quarantined_qty`: subset of physical stock stated to be segregated.
- `unsegregated_qty`: subset of physical stock not yet confirmed as separated.

The condition/status fields (`damaged_on_hand_qty`, `quarantined_qty`, and `unsegregated_qty`) describe subsets of physical on-hand stock. They are **not additional inventory movements** and must never be added to `physical_on_hand_qty`. If categories overlap, do not sum them.

A baseline equation for a location is:

`expected_physical_on_hand = opening_received + transfer_in - transfer_out - sold - returned - approved_disposed`

Then compare expected physical on-hand with the caller-reported `physical_on_hand_qty`. Any difference becomes an exception. For a network-level view, transfers must cancel out across sending and receiving locations. Never count a transfer twice or treat a transfer as recovered stock. A damaged unit still physically present remains part of physical on-hand stock; it is not counted as a separate movement. Only count a unit as disposed when an authorized disposition and required evidence exist.

If the data is incomplete, mark reconciliation as `pending_data`; do not declare it reconciled merely because a partial sum happens to match.

Possible reconciliation statuses:

- `pending_data`
- `reconciled`
- `under_reported`
- `over_reported`
- `transfer_unverified`
- `movement_unverified`
- `requires_human_review`

A report is `reconciled` only when all required quantities and movements are accounted for and no blocking exception remains.

## 4.7 Workflow G — Discrepancy investigation

When reconciliation detects a discrepancy:

- Create a `discrepancy_case` with expected quantity, reported quantity, difference, relevant records, reason code, and severity.
- Create a task assigned to the most appropriate party.
- Generate a targeted question from structured exception data.
- The LLM may phrase the question conversationally, but cannot change the calculation.
- Keep the case open until new evidence or a corrected report resolves it.
- If the caller is uncertain, refuses, or cannot explain the difference, mark for human review.

Examples:

- Transfer quantity is missing a destination: contact the transferring outlet and request destination details.
- Destination outlet has not confirmed transfer-in: contact destination outlet.
- Report exceeds shipped quantity: ask whether there were prior transfers in or another batch was mixed in.
- Report is lower than expected: ask about sales, transfers, returns, damaged stock, warehouse stock, or a miscount.

## 4.8 Workflow H — Follow-ups and retries

Use a background worker and database-backed task queue. Never rely solely on in-memory timers.

Example retry policy (configurable):

- Attempt 1: initial outreach.
- Attempt 2: later permitted window if no answer.
- Attempt 3: final retry after a longer interval.
- Then mark `unreachable` and create a human task.

Do not retry immediately after a clear refusal or opt-out. Do not retry a completed task. Respect calling hours, local timezone, provider rate limits, opt-out status, and incident priority.

Follow-up reasons must be explicit, such as `no_answer`, `busy`, `discrepancy`, `quarantine_unconfirmed`, `transfer_destination_unverified`, or `pickup_confirmation_pending`.

## 4.9 Workflow I — Collection coordination

For MVP, use simulated transporter records and manager-approved collection requests.

The system may collect:

- Available transporter capacity.
- Collection time windows.
- Outlet handover window.
- Reported number of units ready for collection.
- Transporter acceptance/confirmation.

The system may propose a schedule and ask the manager to approve it. After approval, it can call the outlet/transporter to communicate the approved schedule.

A pickup request lifecycle:

`draft → awaiting_manager_approval → approved → offered_to_transporter → accepted → scheduled → collected_pending_evidence → verified_collected`

Possible exception states: `rejected`, `cancelled`, `failed`, `needs_reschedule`.

A verbal statement that collection occurred is not sufficient for `verified_collected`. Require an authorized proof-of-pickup record, evidence, or manager verification.

## 4.10 Workflow J — Incident closure

A recall can be closed only by an authorized human manager and only after required closure checks pass. Example checks:

- All affected distribution records have a final status.
- All outlets are contacted or have an approved unresolved disposition.
- All blocking discrepancies are resolved or formally accepted by the manager with a reason.
- Quarantine/recovery statuses are accounted for.
- Required evidence is attached or exceptions are recorded.
- A final summary has been generated.

The AI can prepare a closure checklist and summary. It cannot approve closure.

---

# 5. Voice agent behaviour and conversation design

## 5.1 Agent identity

Name: **RecallOps AI Coordinator**.

The agent must always disclose that it is an AI assistant. It should say it is calling on behalf of the named manufacturer. Do not impersonate a human employee.

## 5.2 Tone

- Calm, clear, respectful, professional.
- Short sentences suitable for a phone call.
- One question at a time.
- Confirm numbers and product identifiers slowly.
- Avoid legal or safety conclusions that are not in approved instructions.
- Do not pressure or threaten a retailer.

## 5.3 Example opening

“Hello, this is the RecallOps AI assistant calling on behalf of FreshSip. This is an automated AI call about a product recall. May I speak with the manager or the person responsible for product inventory at this location?”

After verification:

“Thank you. FreshSip has issued a recall for Mango Juice, batch FS-204. The approved instruction is to stop selling this batch and separate any remaining units from saleable stock. I’ll ask a few questions so the quality team can coordinate the next steps.”

## 5.4 Example inventory conversation

The backend knows that Store A was shipped 200 units.

Agent: “Our distribution record shows 200 bottles delivered to this location. Is that correct?”

Caller: “Yes.”

Agent: “How many bottles are physically at this location now, including any damaged bottles?”

Caller: “150.”

Agent: “How many of those 150 are damaged?”

Caller: “30 are damaged, and 120 are intact.”

Agent: “How many of the original 200 were sold before the stop instruction?”

Caller: “50.”

Agent: “Were any transferred to another branch, returned, or disposed of under an approved instruction?”

Caller: “No.”

Agent: “Let me confirm: 150 bottles are physically at this location, including 30 damaged bottles; 50 were sold; and there were no transfers, returns, or approved disposals. Is that correct?”

Caller: “Correct.”

Backend validates the report. Agent then asks: “Have all 150 bottles at this location, including the damaged bottles, been separated from saleable stock?”

If yes, record `quarantine_claimed=true` with the contact, timestamp, and call ID. Do not record independent verification unless evidence is supplied and accepted.

## 5.5 What the agent must never do

- Never invent batch details, quantities, instructions, deadlines, or pickup windows.
- Never say a report is reconciled unless backend result confirms it.
- Never claim that an email, SMS, pickup, or escalation was sent unless the tool result confirms success.
- Never authorize disposal, resale, relabelling, release, or destruction.
- Never change the approved recall notice.
- Never disclose details to an unverified person if the company requires verification.
- Never ask for payment-card, banking, password, or unrelated sensitive information.
- Never treat a phone transcript as proof of physical stock condition.
- Never mark an outlet complete because the call ended successfully.

## 5.6 Conversation state

Implement a controlled state machine; do not depend only on prompt wording.

Suggested states:

- `INTRODUCTION`
- `CONTACT_VERIFICATION`
- `RECALL_NOTICE`
- `BATCH_RECEIPT_CONFIRMATION`
- `STOCK_COLLECTION`
- `TRANSFER_DETAILS`
- `QUANTITY_READBACK`
- `QUARANTINE_CONFIRMATION`
- `EVIDENCE_REQUEST`
- `NEXT_ACTION_SUMMARY`
- `CALLBACK_SCHEDULING`
- `HUMAN_ESCALATION`
- `COMPLETED`

Persist state transitions per call. If the call drops, the next call should resume from the current outstanding task using current database records—not replay the entire script blindly.

---

# 6. AI tools / function contracts

The LLM must use narrowly scoped tools. It must not have generic SQL access or unrestricted database credentials.

Implement the following application service functions and expose them to the LLM only when relevant to the current conversation.

## 6.1 `get_recall_context`

Input:
```json
{ "recall_id": "uuid", "outlet_id": "uuid" }
```

Output includes only the required context: manufacturer name, approved product/batch details, approved instructions, outlet identity, shipment quantities, current workflow state, and unresolved task summaries.

## 6.2 `verify_business_contact`

Input:
```json
{ "outlet_id": "uuid", "claimed_contact_name": "string", "verification_method": "registered_contact|store_code|manager_callback" }
```

Output: `verified`, `not_verified`, or `human_review_required`, with a non-sensitive reason. Do not expose stored secrets in tool output.

## 6.3 `get_shipment_details`

Input:
```json
{ "recall_id": "uuid", "outlet_id": "uuid" }
```

Output: shipment reference, shipped quantity, delivery date, batch/SKU, and linked transfer-in records. Treat source records as authoritative unless flagged.

## 6.4 `record_inventory_report`

Input:
```json
{
  "recall_id": "uuid",
  "outlet_id": "uuid",
  "report_version_id": "uuid|null",
  "physical_on_hand_qty": 150,
  "damaged_on_hand_qty": 30,
  "quarantined_qty": 150,
  "sold_qty": 50,
  "returned_qty": 0,
  "approved_disposed_qty": 0,
  "transfer_out_qty": 0,
  "transfer_in_qty": 0,
  "caller_confirmed": true,
  "location_notes": "string|null"
}
```

Output: persisted report ID, validation status, reconciliation status, exception summary, and permitted next action. The backend must validate non-negative integers, duplicate submissions, quantity consistency, and report versioning.

Important: this is an illustrative contract. Adapt fields to the final inventory ledger design. Do not allow the LLM to submit `reconciled=true` or set a trusted reconciliation result.

## 6.5 `record_transfer_details`

Input:
```json
{
  "recall_id": "uuid",
  "from_outlet_id": "uuid",
  "to_outlet_code_or_name": "string",
  "quantity": 30,
  "caller_confirmed": true
}
```

Output: transfer record ID, destination match status, and next action. If destination is unknown, create an unresolved destination task instead of inventing a location.

## 6.6 `record_quarantine_assertion`

Input:
```json
{
  "recall_id": "uuid",
  "outlet_id": "uuid",
  "physical_on_hand_qty": 150,
  "quarantined_qty": 150,
  "caller_confirmed": true,
  "notes": "string|null"
}
```

Output: assertion record ID and whether evidence or human review is required. This tool records a caller's statement only; it must not certify physical quarantine.

## 6.7 `create_discrepancy_case`

Input: structured exception code and relevant IDs. Backend computes all amounts; agent cannot provide or override the difference.

## 6.8 `get_pending_actions`

Input: recall ID and outlet ID. Output only pending action descriptions that are safe to disclose to the verified caller.

## 6.9 `create_pickup_request`

Input: outlet ID, reported quantity ready, preferred windows, and manager-approved plan reference. If approval is missing, create a draft request only. Do not directly mark it scheduled or collected.

## 6.10 `schedule_callback`

Input: outlet ID, recall ID, proposed callback time, reason. Backend validates timezone, calling window, contact policy, and duplicate tasks.

## 6.11 `escalate_to_manager`

Input: recall ID, outlet ID, reason code, short factual summary, urgency. Output escalation record ID and delivery status.

## 6.12 `end_call_with_outcome`

Input: call session ID, outcome code, summary, next task ID if any. Backend finalizes the call session. Do not put raw unredacted sensitive data in the summary.

---

# 7. Application architecture

## 7.1 Recommended stack

Use this stack unless the existing repository already has a sound equivalent:

### Frontend
- Next.js (App Router) + TypeScript.
- React.
- Tailwind CSS.
- A consistent accessible component system (for example shadcn/ui if already installed or a similar component library).
- React Hook Form + Zod for forms and validation.
- TanStack Query or the project's existing data-fetching pattern.

### Backend
- Python 3.11+ (Twilio TAC documentation supports Python 3.10+; choose a currently supported runtime).
- FastAPI.
- Pydantic v2.
- SQLAlchemy 2.x or SQLModel (choose one; do not mix patterns without reason).
- Alembic migrations.
- PostgreSQL.
- Redis + a worker such as Celery, RQ, or Dramatiq for scheduled/retry tasks. For the smallest local demo, a database-backed worker may be used, but do not use in-memory timers as the only scheduler.

### Voice and AI
- Twilio Agent Connect (TAC) Python SDK.
- Twilio Conversation Relay for speech-to-text / text-to-speech transport.
- OpenAI or Gemini through a provider abstraction. Use whichever API key is actually supplied; never assume access to a model.
- LLM tool/function calling for application tools.

### Storage and deployment
- Supabase Storage or compatible private object storage for CSV/evidence files.
- Docker Compose for local development.
- Deploy frontend and backend separately or as a clearly documented single deployment if the repository architecture dictates.

## 7.2 Architecture principles

- The backend is the source of truth.
- LLM is a conversational interface and task interpreter, not the database or policy authority.
- Business calculations are deterministic Python functions with unit tests.
- Telephony is behind an adapter interface so another provider can be substituted if regional availability or compliance requires it.
- All important state is persisted.
- Calls and follow-ups are asynchronous jobs.
- Every business mutation creates an audit event.
- All API routes enforce tenant and role permissions.
- The application must work in demo mode without external telephony credentials.

## 7.3 High-level data flow

```text
Next.js dashboard
      |
      | HTTPS REST / session auth
      v
FastAPI application
      |
      +---- PostgreSQL (source of truth)
      |
      +---- Redis / job worker (call jobs, retries, reminders)
      |
      +---- Object storage (CSV and evidence)
      |
      +---- Recall workflow engine
      |          |
      |          +---- deterministic reconciliation service
      |          +---- policy / permission checks
      |          +---- task and escalation service
      |
      +---- AI agent service
                 |
                 +---- LLM provider + restricted tools
                 |
                 +---- Twilio Agent Connect VoiceChannel
                             |
                             +---- Conversation Relay
                                         |
                                         +---- external phone participant
```

## 7.4 Important Twilio design detail

Twilio Agent Connect is middleware that connects an existing LLM application to Twilio channels; it is not itself the agent's reasoning runtime. The application must still implement the LLM callback, system instructions, business tools, state loading, tool execution, and error handling.

Use the official TAC Python SDK and current official code examples. Current official documentation shows:

- Install: `pip install twilio-agent-connect[server]`
- Configure Twilio credentials and `TWILIO_VOICE_PUBLIC_DOMAIN`.
- Create `TAC`, configure a `VoiceChannel`, register `on_message_ready`, and start `TACFastAPIServer`.
- For outbound voice, use `voice_channel.initiate_outbound_conversation(...)` with `InitiateVoiceConversationOptions`, a secure WebSocket URL, and Conversation Relay TwiML options.

Do not copy a stale snippet blindly. Inspect the installed SDK version and current official Python API reference; signatures can evolve.

---

# 8. Telephony provider abstraction and India deployment gate

## 8.1 Telephony adapter interface

Create a provider-independent interface, for example:

```python
class VoiceProvider:
    async def start_outbound_call(self, request) -> CallStartResult: ...
    async def get_call_status(self, provider_call_id: str) -> CallStatus: ...
    async def terminate_call(self, provider_call_id: str) -> None: ...
    async def validate_webhook(self, request) -> bool: ...
```

Implement `TwilioTACVoiceProvider` using the current official Agent Connect SDK. Implement `MockVoiceProvider` for local tests and hackathon demo mode. Provider selection must come from configuration, for example `VOICE_PROVIDER=mock|twilio_tac`.

The frontend must clearly display whether it is using `LIVE TELEPHONY` or `SIMULATED DEMO` mode. Do not fabricate live call SIDs or show simulated transcripts as real calls.

## 8.2 Twilio implementation requirements

- Use Twilio Agent Connect Python SDK and Conversation Relay.
- Keep the TAC server running while calls are active.
- Use a publicly reachable HTTPS/WSS domain for the voice callback/WebSocket endpoint.
- Validate Twilio webhook/WebSocket signatures as documented.
- Persist provider call identifiers and TAC conversation identifiers.
- Handle call status callbacks, conversation end, WebSocket disconnects, and interrupted turns.
- Cancel pending LLM generation or stale tool operations on interruption where possible.
- Store concise structured call outcomes separately from the transcript.
- Never put credentials in source code or browser-visible environment variables.

## 8.3 India-specific readiness warning

The current Twilio India Voice Guidelines state that outbound calls to Indian PSTN numbers can only be made from international (non-Indian) numbers. They also warn about consent for the specific communication purpose and the possibility of carrier blocks for high volumes of short-duration calls. Twilio's help documentation separately states that outbound calls cannot originate using Indian (+91) caller IDs, including verified +91 caller IDs.

TRAI's commercial communications framework describes product recall and safety information within its service-communication context, but the exact classification, sender registration, consent, routing, and telecom-provider requirements depend on the actual deployment and must be reviewed with the relevant telecom provider and qualified Indian telecom counsel.

Therefore:

- Do not assume Twilio can make domestic Indian-origin outbound calls.
- Do not assume a non-Indian caller ID automatically makes a campaign compliant.
- Before enabling Indian PSTN calls, confirm current product eligibility, account approval, caller ID rules, recipient consent/contact basis, time windows, and any applicable registration requirements with Twilio and the relevant telecom provider/legal adviser.
- Keep bulk calling disabled by default.
- Make a single test call only to a number controlled by the project team and only after checking provider/account requirements.
- If a compliant Twilio route is unavailable, use the mock provider for the demo or integrate a locally compliant provider through the adapter. Do not bypass telecom restrictions.

---

# 9. Database design

Use PostgreSQL with UUID primary keys, UTC timestamps, foreign keys, indexes, and tenant scoping. Use soft deletion only where appropriate; audit events should be append-only.

The following is a logical schema. The coding agent should convert it into real Alembic migrations, with correct constraints and indexes.

## 9.1 Core tables

### `companies`
- `id` UUID PK
- `name`
- `timezone`
- `created_at`

### `users`
- `id` UUID PK
- `company_id` FK
- `name`
- `email` unique within the relevant auth domain
- `password_hash` or external auth subject
- `role` enum
- `is_active`
- `created_at`

### `products`
- `id` UUID PK
- `company_id` FK
- `sku`
- `name`
- `description`
- unique `(company_id, sku)`

### `recalls`
- `id` UUID PK
- `company_id` FK
- `product_id` FK
- `reference_code`
- `batch_number`
- `reason_code`
- `severity`
- `status` enum (`draft`, `pending_approval`, `active`, `paused`, `closing_review`, `closed`, `cancelled`)
- `approved_instructions`
- `approved_by_user_id`
- `approved_at`
- `effective_at`
- `created_by_user_id`
- `created_at`, `updated_at`

### `partners`
- `id` UUID PK
- `company_id` FK
- `partner_code`
- `name`
- `partner_type` (`retailer`, `distributor`, `warehouse`, `transporter`)
- `parent_partner_id` nullable self-FK
- `phone_e164`
- `email`
- `address fields`
- `timezone`
- `preferred_language`
- `contact_name`
- `contact_consent_status` / `contact_basis`
- `do_not_call_at` nullable
- `is_active`

### `shipments`
- `id` UUID PK
- `company_id` FK
- `recall_id` FK
- `partner_id` FK (destination)
- `shipment_reference`
- `quantity` non-negative integer
- `shipment_date`
- `source_system` (`csv`, `manual`, `integration`)
- `created_at`

### `inventory_transfers`
- `id` UUID PK
- `recall_id` FK
- `from_partner_id` FK
- `to_partner_id` nullable FK
- `destination_name_raw` nullable
- `quantity` non-negative integer
- `status` (`reported`, `destination_pending`, `destination_confirmed`, `rejected`, `resolved`)
- `reported_by_call_id` nullable
- `created_at`

### `inventory_reports`
- `id` UUID PK
- `recall_id` FK
- `partner_id` FK
- `version_number`
- `physical_on_hand_qty` (total physical stock at the location)
- `damaged_on_hand_qty` (subset of physical_on_hand)
- `quarantined_qty` (subset of physical_on_hand)
- `sold_qty`
- `returned_qty`
- `approved_disposed_qty`
- `transfer_out_qty`
- `transfer_in_qty`
- `caller_confirmed`
- `reported_by_contact`
- `source_call_id` nullable FK
- `supersedes_report_id` nullable FK
- `reconciliation_status`
- `created_at`
- Unique `(recall_id, partner_id, version_number)`

### `discrepancy_cases`
- `id` UUID PK
- `recall_id` FK
- `partner_id` FK
- `inventory_report_id` FK nullable
- `exception_code`
- `expected_qty` nullable
- `reported_qty` nullable
- `difference_qty` nullable
- `severity`
- `status` (`open`, `investigating`, `resolved`, `accepted_by_manager`)
- `resolution_notes`
- `resolved_by_user_id` nullable
- `resolved_at` nullable
- `created_at`, `updated_at`

### `tasks`
- `id` UUID PK
- `company_id` FK
- `recall_id` FK
- `partner_id` nullable FK
- `task_type`
- `reason_code`
- `priority`
- `status` (`pending`, `queued`, `in_progress`, `completed`, `failed`, `cancelled`, `escalated`)
- `attempt_count`
- `next_attempt_at`
- `assigned_to_user_id` nullable
- `idempotency_key` unique
- `created_at`, `updated_at`

### `call_sessions`
- `id` UUID PK
- `company_id` FK
- `recall_id` FK
- `partner_id` FK
- `task_id` FK nullable
- `provider` (`twilio_tac`, `mock`)
- `provider_call_id` nullable unique
- `tac_conversation_id` nullable
- `direction` (`outbound`, `inbound`)
- `status` (`queued`, `initiated`, `ringing`, `in_progress`, `completed`, `no_answer`, `busy`, `failed`, `cancelled`)
- `outcome_code`
- `started_at`, `ended_at`
- `duration_seconds`
- `recording_url` nullable and only if recording is legally enabled
- `created_at`

### `call_events`
- `id` UUID PK
- `call_session_id` FK
- `event_type`
- `speaker`
- `text` (redacted/retention-governed transcript text)
- `metadata_json`
- `occurred_at`

### `pickup_requests`
- `id` UUID PK
- `recall_id` FK
- `partner_id` FK
- `transporter_partner_id` nullable FK
- `quantity`
- `proposed_window_start`, `proposed_window_end`
- `status`
- `approved_by_user_id` nullable
- `approved_at` nullable
- `proof_of_pickup_file_id` nullable
- `created_at`, `updated_at`

### `evidence_files`
- `id` UUID PK
- `company_id` FK
- `recall_id` FK
- `partner_id` FK nullable
- `file_type`
- `storage_key`
- `original_filename`
- `mime_type`
- `size_bytes`
- `uploaded_by` / source
- `verified_by_user_id` nullable
- `verified_at` nullable
- `created_at`

### `audit_events`
- `id` UUID PK
- `company_id` FK
- `actor_type` (`user`, `ai_agent`, `system`, `external_contact`)
- `actor_id` nullable
- `entity_type`
- `entity_id`
- `action`
- `before_json` nullable
- `after_json` nullable
- `correlation_id`
- `created_at`

## 9.2 Database integrity rules

- Every tenant-owned table must be scoped by `company_id` directly or through a constrained parent relationship.
- Use foreign keys and database constraints, not only frontend validation.
- Quantities must be non-negative integers.
- Preserve report versions; do not overwrite earlier caller reports.
- Use transactions when creating a report, reconciliation result, discrepancy case, and follow-up task.
- Use idempotency keys for call starts, task creation, and webhook processing.
- Store all timestamps in UTC; render in the user's or partner's timezone.
- Audit important mutations, including AI tool actions.
- Do not store credentials or unnecessary sensitive information in transcripts or tool logs.

---

# 10. Backend API specification

Use a versioned REST API prefix: `/api/v1`.

All authenticated endpoints must enforce company tenant scoping and role permissions.

## 10.1 Authentication / current user

- `GET /api/v1/me` — return current user and permissions.

Use the repository's existing authentication provider if one exists. Otherwise implement a secure standard auth mechanism; do not create a homemade password system without password hashing, session security, rate limits, and CSRF protections where relevant.

## 10.2 Dashboard

- `GET /api/v1/dashboard/summary?recall_id=...`
  - Returns counts for affected outlets, outreach status, reconciled reports, open discrepancies, quarantine assertions, pickup statuses, and overdue tasks.
- `GET /api/v1/dashboard/activity?recall_id=...`
  - Returns a paginated activity timeline.

## 10.3 Recalls

- `POST /api/v1/recalls` — create draft.
- `GET /api/v1/recalls` — list with filters and pagination.
- `GET /api/v1/recalls/{recall_id}` — details.
- `PATCH /api/v1/recalls/{recall_id}` — update editable draft fields.
- `POST /api/v1/recalls/{recall_id}/submit-for-approval`.
- `POST /api/v1/recalls/{recall_id}/approve` — manager only.
- `POST /api/v1/recalls/{recall_id}/activate` — manager only after validation.
- `POST /api/v1/recalls/{recall_id}/pause`.
- `POST /api/v1/recalls/{recall_id}/request-closure`.
- `POST /api/v1/recalls/{recall_id}/close` — manager only; validate closure checklist.

## 10.4 Manifest import

- `POST /api/v1/recalls/{recall_id}/manifest/preview` — upload CSV, return valid/invalid row preview and normalized values.
- `POST /api/v1/recalls/{recall_id}/manifest/commit` — commit a preview token; require explicit confirmation.
- `GET /api/v1/recalls/{recall_id}/manifest/errors/{import_id}` — downloadable invalid-row report.

## 10.5 Partners and outlets

- `GET /api/v1/recalls/{recall_id}/partners` — affected partners with status filters.
- `GET /api/v1/recalls/{recall_id}/partners/{partner_id}` — outlet detail, distribution, current report, discrepancy, calls, tasks.
- `PATCH /api/v1/partners/{partner_id}` — contact details and permitted contact preferences.

## 10.6 Tasks and campaigns

- `POST /api/v1/recalls/{recall_id}/outreach-campaigns` — create outreach campaign; manager/operator permission.
- `POST /api/v1/tasks/{task_id}/start-call` — queue one call.
- `POST /api/v1/tasks/{task_id}/retry` — manager/operator permission and policy validation.
- `GET /api/v1/tasks` — filter by recall, partner, type, status, due date.
- `PATCH /api/v1/tasks/{task_id}` — restricted status/assignment update.

## 10.7 Calls

- `GET /api/v1/calls/{call_id}` — call status/outcome.
- `GET /api/v1/calls/{call_id}/events` — paginated transcript/event timeline, permission protected.
- `POST /api/v1/calls/{call_id}/cancel` — cancel only if provider supports it and call is cancellable.

Twilio/TAC internal endpoints are mounted according to the official SDK configuration; do not expose internal TAC webhook routes as general authenticated dashboard APIs.

## 10.8 Inventory and discrepancies

- `GET /api/v1/recalls/{recall_id}/inventory-summary`.
- `GET /api/v1/recalls/{recall_id}/discrepancies`.
- `GET /api/v1/discrepancies/{case_id}`.
- `POST /api/v1/discrepancies/{case_id}/resolve` — human resolution with reason/evidence.
- `POST /api/v1/discrepancies/{case_id}/accept` — manager-only acceptance with mandatory reason; does not pretend data was reconciled.

## 10.9 Collection

- `POST /api/v1/pickups` — create draft collection request.
- `POST /api/v1/pickups/{pickup_id}/approve` — manager approval.
- `POST /api/v1/pickups/{pickup_id}/confirm-transporter`.
- `POST /api/v1/pickups/{pickup_id}/mark-collected` — requires proof/evidence and authorized verification.
- `GET /api/v1/pickups`.

## 10.10 Files and evidence

- `POST /api/v1/evidence/upload-url` — create short-lived signed upload URL.
- `POST /api/v1/evidence/complete` — confirm upload metadata.
- `GET /api/v1/evidence/{file_id}` — authorized signed download URL.

Validate MIME type, size, file name, storage path, and access rights. Never trust client-provided storage URLs.

## 10.11 API conventions

- Use Pydantic request/response schemas.
- Return consistent structured errors.
- Validate all UUIDs and enums.
- Use pagination on lists.
- Add request/correlation IDs.
- Use explicit 401/403/404/409/422/429/500 behaviours.
- Return 409 for duplicate or invalid state transitions.
- Return a task/call resource immediately for long-running actions.

---

# 11. Frontend application specification

The interface should look like a professional operations command center, not a generic admin template. Use a clean, restrained visual system, strong data hierarchy, readable tables, responsive layouts, and accessible controls. Avoid excessive gradients, decorative dashboards, and fake analytics.

## 11.1 Main navigation

- Overview
- Recalls
- Partners / Outlets
- Calls
- Tasks & Escalations
- Collection Requests
- Audit Log
- Settings

## 11.2 Pages

### A. Login
- Company-branded sign-in.
- Clear invalid-login and session-expired states.

### B. Overview dashboard
Show:
- Active recalls.
- Affected outlets.
- Calls completed / unanswered / failed.
- Reports received.
- Reconciled reports.
- Open discrepancies.
- Quarantine confirmations (label these as reported assertions unless verified).
- Collection requests awaiting approval / scheduled / verified collected.
- Overdue tasks.
- Recent activity feed.

Every metric should link to the filtered records behind it. Do not fabricate values.

### C. Recall list
Table columns:
- Recall reference.
- Product / batch.
- Severity.
- Status.
- Affected outlets.
- Acknowledgement progress.
- Open exceptions.
- Created date.
- Owner.

### D. Create recall wizard
Steps:
1. Product and batch.
2. Recall details and severity.
3. Approved instructions and safety boundaries.
4. Contact window / language.
5. Manifest upload.
6. Preview and validate.
7. Review and submit for approval.

### E. Recall detail / command center
Header:
- Recall reference, product, batch, severity, status.
- Approved instructions summary.
- Pause / resume / close actions according to permission.

Tabs:
- Overview.
- Affected outlets.
- Inventory reconciliation.
- Calls and conversations.
- Discrepancies.
- Collection.
- Evidence.
- Audit timeline.

### F. Outlet detail
Show:
- Outlet and verified contact details.
- Original shipment records.
- Transfer-in / transfer-out records.
- Latest inventory report and earlier versions.
- Reconciliation result with calculation breakdown.
- Quarantine assertion and evidence status.
- Call history.
- Outstanding tasks.
- A clearly visible `Call Outlet` action if eligible.

### G. Live call view
Show:
- Call status.
- Outlet and recall context.
- Live event/transcript feed, if available.
- Extracted fields only when saved/confirmed.
- Ended call outcome.
- Clear live vs simulated mode label.

### H. Tasks and escalations
Filter by status, priority, due date, recall, outlet, and task type. Show next action and owner. Provide safe manual retry and reassignment actions.

### I. Collection page
Show proposed/approved/accepted/scheduled/collected states. Distinguish `reported ready`, `scheduled`, `claimed collected`, and `verified collected`.

### J. Audit log
Filterable immutable event history with actor, action, timestamp, entity, and correlation ID. Restrict transcript and sensitive detail visibility by role.

## 11.3 UI states

Every page must include:
- Loading state.
- Empty state.
- Error state with retry.
- Permission-denied state.
- Validation feedback.
- Success feedback only after backend confirmation.
- Pagination or virtualization for large lists.

## 11.4 Frontend quality requirements

- Responsive desktop-first but usable on tablet/mobile.
- Accessible labels, focus order, keyboard controls, and semantic HTML.
- Do not put secrets in client-side variables.
- Use optimistic updates only for reversible actions; for calls and approvals, show pending until server confirms.
- Use real API data, not hard-coded dashboard cards, except explicit seeded demo data.

---

# 12. Workflow engine and status models

Keep status dimensions separate. A call being completed does not mean the recall task is completed; a caller acknowledging a notice does not mean stock is quarantined; a stock report being reconciled does not mean stock has been recovered.

## 12.1 Recall status

`draft → pending_approval → active ↔ paused → closing_review → closed`

`cancelled` is an explicitly authorized terminal state.

## 12.2 Outlet recall status

Suggested values:

- `not_contacted`
- `call_queued`
- `calling`
- `no_answer`
- `contacted_unverified`
- `notice_acknowledged`
- `inventory_pending`
- `inventory_reported`
- `reconciliation_pending`
- `discrepancy_open`
- `quarantine_reported`
- `quarantine_evidence_pending`
- `quarantine_verified`
- `pickup_pending`
- `pickup_scheduled`
- `claimed_collected`
- `verified_collected`
- `escalated`
- `unreachable`
- `closed_by_manager`

Do not force all statuses into one linear sequence. Use separate boolean/enum dimensions where needed (communication, inventory, quarantine, recovery, exception resolution) and derive an overall display status. This avoids states that become contradictory.

## 12.3 Call status

`queued → initiated → ringing → in_progress → completed`

Alternative terminal results: `no_answer`, `busy`, `failed`, `cancelled`.

## 12.4 Task status

`pending → queued → in_progress → completed`

Alternative states: `failed`, `cancelled`, `escalated`.

## 12.5 State transition validation

All transitions must be performed through a workflow service with permission checks and audit events. The frontend and LLM cannot directly set arbitrary status values.

---

# 13. Background processing, retries, and idempotency

Use a job queue for:

- Starting outbound calls.
- Call status synchronization.
- Retry scheduling.
- Task due-date evaluation.
- CSV processing if large.
- Evidence processing.
- Incident summary generation.

Every job must have:

- Unique job ID.
- Idempotency key.
- Retry policy.
- Maximum attempts.
- Error details.
- Correlation ID.
- Created/started/completed timestamps.

Webhook processing must be idempotent. Twilio or another provider may retry callbacks. Store provider event IDs or deterministic deduplication keys and avoid repeating business mutations for duplicate webhook delivery.

For a call-start job, ensure two browser clicks or a network retry cannot place two calls for the same task. Use a DB transaction and unique active-call constraint or an explicit call-start idempotency table.

---

# 14. Security, privacy, and compliance requirements

This application handles business contact data, recall details, operational inventory, transcripts, and possibly evidence files. Treat these as sensitive operational records.

## 14.1 Minimum security baseline

- HTTPS for all production web/API endpoints.
- WSS for voice WebSocket endpoints.
- Validate Twilio webhook and WebSocket signatures according to the current official documentation.
- Store Twilio and LLM credentials in a server-side secret manager or protected environment configuration.
- Never commit `.env` files or credentials.
- Restrict CORS to known origins.
- Use secure cookies/session settings if cookie auth is used.
- Rate limit login, uploads, call initiation, and sensitive endpoints.
- Validate and sanitize uploaded files.
- Use private object storage and expiring signed URLs.
- Encrypt sensitive data at rest where the platform supports it.
- Log security events without leaking secrets or full sensitive transcripts.
- Use least-privilege service credentials.
- Apply tenant isolation in every query and mutation.
- Add tests that attempt cross-company record access.

## 14.2 Transcript and recording handling

- Do not enable call recording by default.
- If recording is enabled, obtain the required notice/consent and verify applicable law/provider requirements first.
- Store only the transcript and event detail needed for audit and follow-up.
- Define retention/deletion policies with the deploying organization.
- Redact accidental secrets or sensitive personal information from logs where possible.
- Display transcript access according to role.

## 14.3 AI safety and human control

The AI is not authorized to make final product-safety, legal, disposal, release, destruction, or recall-closure decisions. It may report facts and recommend next steps using approved policy. Any high-risk or ambiguous case must be escalated to a human.

## 14.4 India telecommunication compliance

Telephony must be checked against current Twilio country guidelines, TRAI rules, telecom-provider terms, recipient consent/contact basis, caller ID availability, and any sender/template/registration requirements applicable to the actual channel and purpose. Get qualified local legal/provider advice before a real campaign. The software must make this configuration explicit and keep calling disabled until an administrator marks the telephony compliance checklist as reviewed.

---

# 15. Observability and error handling

Implement structured logging and metrics.

Track at minimum:

- API request latency and error rate.
- LLM request latency, errors, token usage, and provider.
- Voice connection success/failure.
- Call initiation success/failure.
- Call answer/no-answer/busy rates.
- WebSocket disconnects.
- Agent response latency.
- Tool call success/failure.
- Inventory report validation failures.
- Reconciliation status counts.
- Open discrepancy age.
- Overdue task count.
- Duplicate webhook/job counts.

Each interaction should have a correlation ID that ties together API request, recall, partner, task, call, provider event, tool call, and audit event.

Never log API secrets, auth tokens, complete signed URLs, or unnecessary personal data.

For provider errors, store a normalized internal error code plus the original safe provider error metadata. Show a user-friendly reason and recovery action in the UI.

---

# 16. Testing strategy and acceptance criteria

Do not declare the project complete merely because the UI loads. Implement automated tests and run them.

## 16.1 Backend unit tests

- Quantity arithmetic with exact match.
- Under-reported quantity.
- Over-reported quantity.
- Transfers out without a destination.
- Transfer-in reported by destination but not sender.
- Duplicate inventory report submission.
- Correct report versioning.
- Negative/decimal/invalid quantities rejected.
- Quarantine and damaged quantities cannot exceed physical on-hand quantity; neither is an additional movement.
- A transfer cannot be counted as both a transfer-out and a returned/recovered quantity.
- A report with missing categories remains `pending_data`.
- Only authorized manager can approve instructions, approve pickup, and close recall.

## 16.2 API tests

- Company A cannot view Company B's recall, partner, call, or evidence.
- Invalid CSV rows are reported accurately.
- Manifest preview does not commit records.
- Manifest commit is idempotent.
- Duplicate call start does not create duplicate calls.
- Ineligible contact cannot be called.
- Call outside permitted time window is rejected or deferred.
- Simulated mode creates simulated call data only.
- A failed call does not mark an outlet as acknowledged.
- A completed call does not automatically mark inventory reconciled.
- A verbal quarantine assertion does not mark quarantine verified.
- A verbal pickup claim does not mark stock verified collected.
- Recall cannot be closed while blocking checks remain.

## 16.3 AI conversation tests

Use mocked conversation inputs and evaluate:

- AI discloses its identity.
- AI does not disclose protected details before verification where verification is required.
- AI asks one question at a time.
- AI handles corrections: “I said 120, not 20.”
- AI confirms ambiguous numbers before saving.
- AI does not invent shipment values.
- AI uses backend results rather than making its own calculation claims.
- AI handles interruption and resumes accurately.
- AI escalates a refusal, safety concern, or unresolved discrepancy.
- AI never authorizes disposal/resale/release.

## 16.4 Demo acceptance tests

**Scenario 1 — Clean inventory report**
- Shipment: 200.
- Physical on-hand: 120.
- Sold: 50.
- Damaged: 30.
- Transfers: 0.
- Expected result: quantities account for 200, report is reconciled if all required fields are confirmed, and quarantine is a separate status assertion.

**Scenario 2 — Incomplete inventory report**
- Shipment: 150.
- Physical on-hand: 70.
- Sold: 30.
- Damaged: 20.
- Transfers: 0.
- Expected result: 30 units remain unexplained; report is not reconciled; discrepancy task is created.

**Scenario 3 — Transfer investigation**
- Store B reports 30 transferred to Store C.
- Store C has not confirmed transfer-in.
- Expected result: transfer remains unverified; create destination verification task; do not count as recovered.

**Scenario 4 — No answer**
- Expected result: call session is `no_answer`; retry task scheduled according to policy; outlet not marked acknowledged.

**Scenario 5 — Caller refuses or is not authorized**
- Expected result: do not disclose protected details; record safe outcome; create manager follow-up.

**Scenario 6 — Demo provider**
- Expected result: simulated call appears with a persistent demo label; no fake Twilio call SID; dashboard updates from simulated event data.

---

# 17. Seed data for the first demonstration

Use clearly marked synthetic records. Suggested company: **FreshSip Beverages**. Product: **Mango Juice 500 ml**. Batch: **FS-204**. Recall reference: **REC-2026-001**.

Create three demo outlets:

| Outlet | Shipment | Physical on-hand | Sold | Damaged | Transfer-out | Expected outcome |
|---|---:|---:|---:|---:|---:|---|
| Store A | 200 | 150 | 50 | 30 (subset) | 0 | Exact match: 150 physical + 50 sold = 200 |
| Store B | 150 | 90 | 30 | 20 (subset) | 0 | 30 unexplained: 90 physical + 30 sold = 120 |
| Store C | 300 | 200 | 80 | 20 (subset) | 20 | Source arithmetic balances: 200 physical + 80 sold + 20 transferred = 300; destination confirmation is still required |

In this table, damaged quantity is a subset of physical on-hand stock and is not added again. For the transfer scenario, add a destination outlet/warehouse record and require it to confirm transfer-in. Until confirmed, set the transfer status to `destination_pending`, and mark the network movement as unverified even if the source outlet's arithmetic balances.

Use safe placeholder phone numbers for mock mode. Never place a live call to a random or real customer number from seed data.

---

# 18. Recommended repository structure

Adapt to the existing repository; do not force a rewrite if a suitable structure already exists.

```text
recallops/
├── README.md
├── .env.example
├── docker-compose.yml
├── docs/
│   ├── architecture.md
│   ├── api.md
│   ├── telephony-setup.md
│   ├── demo-script.md
│   └── security-and-compliance.md
├── frontend/
│   ├── app/
│   ├── components/
│   ├── features/
│   │   ├── dashboard/
│   │   ├── recalls/
│   │   ├── partners/
│   │   ├── calls/
│   │   ├── tasks/
│   │   ├── inventory/
│   │   └── pickups/
│   ├── lib/
│   ├── hooks/
│   └── types/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   │   └── v1/
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── repositories/
│   │   ├── services/
│   │   │   ├── recalls.py
│   │   │   ├── manifests.py
│   │   │   ├── inventory.py
│   │   │   ├── reconciliation.py
│   │   │   ├── tasks.py
│   │   │   ├── pickups.py
│   │   │   └── audit.py
│   │   ├── agent/
│   │   │   ├── prompt.py
│   │   │   ├── tools.py
│   │   │   ├── conversation_state.py
│   │   │   └── llm_provider.py
│   │   ├── telephony/
│   │   │   ├── base.py
│   │   │   ├── twilio_tac.py
│   │   │   └── mock.py
│   │   ├── workers/
│   │   └── utils/
│   ├── migrations/
│   ├── tests/
│   └── pyproject.toml
└── scripts/
    ├── seed_demo_data.py
    └── validate_environment.py
```

---

# 19. Delivery plan and implementation order

Build in vertical slices. Each slice should run and be testable before moving on.

## Milestone 0 — Repository audit and setup

- Inspect repository and identify existing frontend/backend, framework versions, auth, styling system, and database.
- Do not overwrite existing work blindly.
- Create implementation plan and list environment variables needed.
- Set up local run scripts and `.env.example`.
- Add health check and database connection check.

**Exit criteria:** Frontend and backend both start; health endpoint works; no secrets committed.

## Milestone 1 — Data foundation

- Implement database models and migrations.
- Seed company, user, product, recall, partners, shipments.
- Implement tenant-scoped repository/services.
- Add audit event service.

**Exit criteria:** Migrations run cleanly; seed script is repeatable; core API tests pass.

## Milestone 2 — Recall and manifest workflow

- Build recall create/list/detail UI.
- Implement draft/approval/activation state.
- Build CSV preview/commit pipeline.
- Show affected outlet list and import errors.

**Exit criteria:** User can create recall and import valid manifest rows without losing invalid-row feedback.

## Milestone 3 — Inventory reconciliation engine

- Implement reconciliation as pure, well-tested Python logic.
- Add report versioning.
- Add transfer records and discrepancy case creation.
- Show calculation breakdown and discrepancy list.

**Exit criteria:** Scenarios 1–3 in Section 16 pass.

## Milestone 4 — Agent tools and mock conversation

- Implement application tool functions and schemas.
- Implement mock voice provider and transcript/event simulator.
- Implement conversation state machine.
- Add a simulated call UI with a clear demo badge.

**Exit criteria:** A scripted mock conversation can save a report, detect a discrepancy, and schedule a follow-up.

## Milestone 5 — Twilio Agent Connect integration

- Verify Twilio account/product availability.
- Read current Agent Connect Python SDK docs and installed package API.
- Configure Conversation Relay.
- Run TAC server with public HTTPS/WSS endpoint.
- Register the LLM callback and tools.
- Initiate one permitted outbound test call.
- Validate signatures and persist provider IDs/events.

**Exit criteria:** A real permitted test call can converse and save a verified structured report. If telephony is unavailable, document the blocker and keep mock mode fully working.

## Milestone 6 — Tasks, retries, escalations

- Implement database-backed worker.
- Add retry policy and calling-hour checks.
- Create targeted discrepancy follow-ups.
- Add manager escalation UI.

**Exit criteria:** No-answer and discrepancy follow-up scenarios pass.

## Milestone 7 — Collection coordination and audit

- Add transporter demo records.
- Add draft/approval/scheduling collection workflow.
- Add proof-of-pickup evidence flow.
- Add audit timeline and incident summary.

**Exit criteria:** Collection cannot reach verified status without manager/evidence validation.

## Milestone 8 — Polish and demo readiness

- Fix responsive layouts and empty/error/loading states.
- Test security boundaries and duplicate event handling.
- Prepare a demo reset/seed command.
- Write deployment and telephony setup docs.
- Prepare a short demo script.

**Exit criteria:** Clean end-to-end demonstration from recall creation to discrepancy investigation and follow-up.

---

# 20. MASTER BUILD INSTRUCTIONS FOR GPT ASTRA

**The following section is the direct instruction set for the coding agent. Follow it as an implementation contract.**

## 20.1 Your role

You are the senior product engineer, solution architect, backend engineer, frontend engineer, AI/voice integration engineer, and QA engineer responsible for implementing RecallOps in the supplied repository.

Your goal is to build a working, coherent, testable MVP—not merely to explain how one could build it.

## 20.2 First actions

1. Inspect the entire repository before changing files.
2. Identify the current working directory, framework, package manager, existing components, API patterns, database, authentication, styling system, and current test setup.
3. Read existing README and project instructions.
4. Identify what already works and preserve it.
5. Create `docs/implementation-plan.md` with the implementation sequence and any repository-specific decisions.
6. Check the current official Twilio Agent Connect Python docs and SDK version before using any class, method, or argument. Use the official docs linked in Section 21.
7. Report any actual blocker—missing credentials, unavailable Twilio product access, unavailable LLM key, or provider restrictions—without inventing credentials or claiming a test passed.

Do not ask the user questions for details that can be handled through safe defaults. Use placeholders and `.env.example` for credentials. Ask only when an essential external decision cannot be made safely from this document.

## 20.3 Implementation rules

- Implement one complete vertical slice at a time.
- Prefer the existing repository's framework and conventions when they are reasonable.
- Do not replace the whole project with a new boilerplate unless the repository is empty or unusable.
- Do not leave core paths as TODOs, placeholders, mock API responses, or static cards.
- Mock only external integrations that genuinely require credentials or external approval, and label mock mode clearly.
- Keep business logic out of React components and out of LLM prompts.
- Use backend service functions for all mutations and calculations.
- Keep the LLM tool list narrow and typed.
- Validate all external input, including CSV, webhooks, LLM tool arguments, and uploaded files.
- Use migrations, not ad hoc database changes.
- Use a consistent error model and structured logs.
- Add tests with every major backend feature.
- Run formatting, linting, type checks, migrations, and tests after relevant changes.
- Fix test failures before declaring a milestone complete.
- Do not claim a command or test passed unless you actually ran it and saw a successful result.
- Do not invent a Twilio Call SID or represent a mock call as live.
- Never commit secrets. Generate `.env.example` with placeholder values only.

## 20.4 Architecture decisions

Unless the repository provides a good reason to do otherwise:

- Frontend: Next.js + TypeScript.
- Backend: FastAPI + Python.
- Database: PostgreSQL.
- Migrations: Alembic.
- Queue: Redis-backed worker or a documented database-backed alternative.
- Voice: Twilio Agent Connect Python SDK + Conversation Relay.
- LLM: configurable provider adapter for OpenAI or Gemini, based on credentials actually available.
- Telephony provider interface: Twilio live adapter plus mock adapter.

Do not make the LLM provider inseparable from the application. Create a small provider interface so switching from OpenAI to Gemini does not require rewriting the business logic.

## 20.5 Build order — do not skip ahead

Build in this order:

1. Repository audit, setup, health checks.
2. Database models, migrations, auth/tenant scope, seed script.
3. Recall create/list/detail and manager approval.
4. CSV manifest preview and commit.
5. Outlet/partner detail page.
6. Deterministic inventory reconciliation and unit tests.
7. Discrepancy case and task creation.
8. Mock voice provider and simulated conversation.
9. LLM tools and controlled conversation state machine.
10. Twilio Agent Connect integration, subject to account and regional availability.
11. Background retries, calling windows, idempotency.
12. Collection coordination and manager approval.
13. Audit timeline, evidence, dashboard metrics.
14. Final QA, security tests, demo data, documentation.

At the end of each step, keep the app runnable. Do not build the entire backend first and leave the UI until the end, or build a beautiful UI using fake APIs.

## 20.6 Mandatory voice agent constraints

The agent must:

- Identify itself as an AI assistant.
- State the manufacturer it represents.
- Verify the contact as required before disclosing sensitive details.
- Use recall instructions only from the approved backend record.
- Ask one question at a time.
- Confirm quantities aloud before saving.
- Call backend tools for all reads/writes.
- Wait for tool result before claiming success.
- Treat inventory calculations returned by backend as authoritative.
- Escalate uncertain, disputed, refused, or high-risk cases.
- Never authorize product disposal, destruction, release, resale, or recall closure.
- Never mark stock collected without evidence and human verification.

## 20.7 Mandatory demo mode

The MVP must be fully demonstrable without paid or configured Twilio credentials.

Implement:

- `VOICE_PROVIDER=mock` default in local development.
- A simulated call session that emits realistic events/transcript turns.
- A clear `SIMULATED DEMO` badge in the UI.
- The same backend report/reconciliation/task services used by live calls.
- A demo scenario that produces a clean inventory report.
- A demo scenario that creates a discrepancy and targeted follow-up.

When `VOICE_PROVIDER=twilio_tac`, require valid server-side credentials and explicit admin enablement. Never silently fall back from failed live telephony to simulated mode; show the failure and require user acknowledgement.

## 20.8 Required user experience

The product must look and behave like a serious recall operations tool. Prioritize clarity and trust over visual effects.

Implement functional pages for:

- Dashboard.
- Recall list.
- Create recall wizard.
- Recall command center.
- Outlet detail.
- Calls and transcripts.
- Tasks and escalations.
- Discrepancies.
- Collection requests.
- Audit log.
- Settings for telephony/demo mode.

Every dashboard number must come from the backend. All call, retry, approve, and close actions must be connected to real backend operations.

## 20.9 Required deliverables

At completion, provide:

1. Working frontend and backend source code.
2. Database migrations.
3. Repeatable seed/demo-data script.
4. `.env.example` containing placeholders only.
5. `README.md` with setup/run/test instructions.
6. `docs/architecture.md`.
7. `docs/telephony-setup.md` with exact Twilio console setup and verified SDK usage.
8. `docs/security-and-compliance.md` with known limitations and India deployment gate.
9. `docs/demo-script.md` with a 3–5 minute demonstration flow.
10. Automated unit/API tests for core workflows.
11. A list of completed features, incomplete features, blockers, and commands actually executed.

## 20.10 Definition of done

The project is done only when:

- A fresh developer can follow README setup instructions.
- Database migrations run successfully.
- Seed data can be created repeatably.
- A user can create and activate a recall using approved instructions.
- CSV preview and commit work.
- Outlet lists and detail screens show real backend data.
- Inventory reconciliation tests pass.
- Discrepancy tasks are generated correctly.
- Mock voice mode completes a full conversation and writes real database records.
- Twilio integration is implemented against the current SDK or its precise blocker is documented.
- A live call is claimed only if a real permitted call was successfully tested.
- Tenant isolation tests pass.
- The UI clearly distinguishes report, assertion, evidence, and verified status.
- No core control is decorative or inert.
- The README, `.env.example`, docs, and demo script are complete.

## 20.11 Final response format from the coding agent

When implementation work is complete, report:

- What was built.
- Architecture and key files created/changed.
- Setup commands.
- Environment variables required.
- How to run frontend/backend/worker.
- How to run migrations and seed data.
- Tests actually run and results.
- How to run mock demo mode.
- How to enable Twilio live mode.
- Any Twilio account, regional, legal, or provider blockers.
- Features not completed and why.

Be honest. Do not state “fully working” if a live external integration has not been tested.

---

# 21. Official technical references to verify during implementation

Use official documentation as the source of truth. Check it again at implementation time because SDK APIs and regional requirements can change.

1. Twilio Agent Connect overview: https://www.twilio.com/docs/conversations/agent-connect/overview
2. Twilio Agent Connect quickstart: https://www.twilio.com/docs/conversations/agent-connect/quickstart
3. Add TAC to your agent: https://www.twilio.com/docs/conversations/agent-connect/build-with-tac
4. Initiate outbound conversations: https://www.twilio.com/docs/conversations/agent-connect/initiate-outbound-conversations
5. TAC channels: https://www.twilio.com/docs/conversations/agent-connect/channels
6. TAC memory and tool patterns: https://www.twilio.com/docs/conversations/agent-connect/memory-and-tool-patterns
7. Conversation Relay TwiML: https://www.twilio.com/docs/voice/twiml/connect/conversationrelay
8. Conversation Relay WebSocket messages: https://www.twilio.com/docs/voice/conversationrelay/websocket-messages
9. Twilio India Voice Guidelines: https://www.twilio.com/en-us/guidelines/in/voice
10. Twilio India verified caller ID guidance: https://help.twilio.com/articles/57566259695003
11. TRAI Advice to Senders: https://www.trai.gov.in/advice-to-senders/
12. TRAI TCCCPR amendment (official PDF): https://www.trai.gov.in/sites/default/files/2025-02/Regulation_12022025.pdf

---

# 22. Final product definition

RecallOps is a **voice-first AI recall execution and coordination platform**. Its central capability is to maintain incident context across many businesses and calls, collect operational facts, validate those facts deterministically, identify unresolved issues, coordinate the correct next action, and preserve an auditable record for human decision-makers.

The MVP should prove one complete incident loop:

**Manufacturer creates recall → outlets are identified → RecallOps calls → inventory is reported → backend reconciles → discrepancy is found → targeted follow-up is created → AI investigates → manager sees the updated verified state.**

Build that loop reliably before expanding into broader logistics or enterprise integrations.
