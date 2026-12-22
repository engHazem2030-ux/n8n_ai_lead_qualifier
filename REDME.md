# AI Website Lead Qualifier & Gmail Drafter (n8n + Gemini)

An automated, production-ready n8n workflow that captures website inquiries via Webhook, qualifies leads using Google Gemini, alerts sales teams on high-intent prospects, logs structured data to Google Sheets, and generates personalized Gmail reply drafts for human review.

![Workflow Architecture](assets/workflow-canvas.png)

## Why This Architecture?
- **Deterministic Routing (`Basic LLM Chain` vs. `AI Agent`):** Uses a single Gemini API call strictly for intent classification and copy generation, while n8n `Switch` and `IF` nodes enforce routing rules with 100% predictability and minimal token cost.
- **Fault-Tolerant Fallback Layer:** Configured with `On Error: Continue` and a JavaScript validation node (`Validate & Enforce Fallback`). If Gemini returns malformed JSON or experiences downtime, the lead is automatically routed to `warm` (`fallback_used = true`) with a safe reply template—ensuring zero lost leads.
- **Human-in-the-Loop Safety:** Grounded system prompts prevent the LLM from inventing pricing or commitments, and all client responses are saved as **Gmail Drafts** rather than auto-sent.

## Workflow Pipeline
1. **Capture & Normalize:** Receives POST JSON payloads (`Website Lead Webhook`), strips whitespace, generates a unique `lead_id`, and validates email syntax (`Clean & Normalize Lead`).
2. **AI Qualification:** Classifies leads into `hot`, `warm`, `cold`, or `spam`, extracts `urgency`, `needed_service`, a 1-sentence `summary`, classification `reason`, and a tailored `draft_reply`.
3. **Archive First:** Logs every submission to `All_Leads` in Google Sheets before routing to guarantee an audit trail.
4. **Smart Routing (`Route by Category`):**
   - **Hot:** Copies lead to `Hot_Leads`, sends an instant internal email alert (`Send Hot Lead Alert`), and creates a Gmail Draft.
   - **Warm / Cold:** Skips alerts and creates a Gmail Draft if `has_valid_email` is `true`.
   - **Spam:** Stops cleanly (`Stop (Spam Ignored)`) without creating drafts or notifications.

## Tech Stack
- **Orchestration:** n8n (Self-hosted via Docker)
- **LLM:** Google Gemini (`Basic LLM Chain`, Temperature `0.2`)
- **Logic & Validation:** JavaScript (n8n Code Nodes)
- **Integrations:** Google Sheets API, Gmail API, Webhooks
- **Demo Frontend:** Vanilla HTML/CSS/JS (`demo/lead-form.html`)

## Quick Setup
1. **Prepare Google Sheets:** Create a spreadsheet with two tabs (`All_Leads` and `Hot_Leads`) and paste these headers into Row 1 (`A1:Q1`) of both tabs:
   ```text
   lead_id | received_at | name | first_name | email | has_valid_email | company | phone | raw_message | source | category | urgency | needed_service | summary | reason | draft_reply | fallback_used