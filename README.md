# FLC Assist — Chatbot Demo

An interactive, self-contained HTML demo of the **Free Look Cancellation (FLC)** chatbot journey — from authentication through eligibility check to resolution or exception-ticket raising. No backend, install, or build step required; the API calls (auth, policy details, SRO/CRM/NGIN check, exception ticket) are simulated with mock data and shown inline as trace cards.

## Files

| File | Description |
|---|---|
| `flc_chatbot_demo.html` | The interactive chatbot demo application |
| `flc_chatbot_flowchart.html` | The visual flowchart of the underlying logic (Mermaid diagram) |
| `README.md` | This file |

## How to run

1. Download `flc_chatbot_demo.html`.
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari) — just double-click it, no server needed.
3. The chat starts automatically, simulating authentication and session start.

## How to use it

1. Select **Free Look Cancellation** from the opening menu.
2. Enter one of the test **policy numbers** below when prompted.
3. Enter the matching **date of birth** (format `DD-MM-YYYY`) to verify identity.
4. Watch the bot call the mock SRO/CRM/NGIN API and branch accordingly.
5. Use **↺ Restart demo** in the sidebar at any point to start over.

## Test scenarios

| Policy Number | DOB | CRM data? | NGIN eligible? | Resulting path |
|---|---|---|---|---|
| `POL1001` | `14-05-1990` | Yes | — | CRM already has a record → bot shows the existing FLC status, request date, refund amount, and remarks directly |
| `POL1002` | `02-11-1988` | No (empty) | Yes | Bot confirms eligibility and instructs the user to raise the request via **CRM or LACP** |
| `POL1003` | `22-03-1995` | No (empty) | No | Bot informs the user the policy isn't eligible and offers to raise an **exception ticket** (form with description + attachment) |
| Any policy number | **wrong DOB** | — | — | Verification fails → bot loops back and re-asks for the policy number, keeping the user within the bot's defined conditions (up to 3 attempts before ending the flow) |

## What the demo shows

- **Authentication & access check** — session start gated on chatbot entitlement, shown as a mock `AUTH` trace.
- **Guided intent selection** — the user is restricted to the supported service (FLC) via quick-reply chips rather than free text, except where an input (policy number, DOB, description) is genuinely required.
- **Policy verification loop** — policy number + DOB are checked together; a mismatch sends the user back into the loop instead of dead-ending the conversation.
- **SRO / CRM / NGIN branching logic**:
  - If the **CRM object has data** → existing FLC status is shown.
  - If CRM is empty → the **NGIN object's eligibility and expiry** are checked.
    - Eligible → directs the user to raise the request via CRM/LACP.
    - Not eligible → offers an **exception ticket** with a form (policyholder & product details, description, attachment).
- **API trace cards** — each backend call (auth, policy-details, verify, sro-check, exception-ticket) is rendered as a compact JSON trace so the flow doubles as an integration reference.
- **Flow tracker sidebar** — visually tracks progress through the six stages: Authenticate → Access & session → Select service → Verify policy → Eligibility check → Resolution.

## Notes

- All data is mocked in-browser (`POLICIES` object in the `<script>` block) — nothing is sent over the network.
- To add more test cases, extend the `POLICIES` object in `flc_chatbot_demo.html` with additional policy numbers and `crm` / `ngin` combinations.
- Pair this with `flc_chatbot_flowchart.html` to see the same logic as a flowchart diagram.
