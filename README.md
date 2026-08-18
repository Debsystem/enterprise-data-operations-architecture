# Enterprise Data Operations & Systems Architecture Portfolio
Welcome to my engineering repository. I specialize in designing and deploying resilient, multi-stage data corridors, backend GTM automations, and context-aware AI pipelines that eliminate manual operational drag and enforce enterprise database hygiene.

---

## 🛠️ Global Technical Core Stack
* **Workflow Orchestration**: n8n, Make.com (Integromat), Zapier
* **Data & Analytics Engine**: SQL, BigQuery, Zoho Analytics, Metabase, Relational Schemas
* **Ecosystem CRM Routing**: HubSpot (Sales/Marketing Architecture), Salesforce CRM Ecosystem Logic
* **AI & Agent Infrastructure**: Model Context Protocol (MCP), Claude Code, OpenAI APIs, Vector Embeddings
* **Protocols & Methods**: REST APIs, JSON Payload Parsing, Webhook Listeners, Retries & Hashing

---

## 📑 Production Case Study: Legacy Ledger & Core GTM Integration

### 1. The Chaos (The Legacy System Architecture)
A high-volume B2B enterprise operator ran completely fragmented commercial infrastructures. The front-end sales pipeline operated independently from the accounting financial ledger (Sage ERP), introducing immense operational drag:
* **The Manual Friction**: Upon transitioning a deal to "Closed-Won," sales representatives had to manually extract customer contracts and copy-paste values into unvalidated spreadsheets for the financial billing department.
* **The Data Bleed**: This manual data-entry loop caused an average **48-hour delay** in customer invoice onboarding. Because fields lacked programmatic validation, billing addresses, country-specific VAT metrics, and ARR variables frequently mismatched, dropping corporate database accuracy below 50%.

### 2. The Solution (What Was Built From Scratch)
I architected and engineered a centralized, real-time automated data corridor connecting the front-end sales pipeline directly to the financial ledger using **n8n, Make.com, custom webhooks, and REST APIs**.

* **Ingestion Logic**: Programmed an asynchronous webhook listener that fires instantly when a contract status switches to closed-won.
* **Normalization Module**: Engineered a data-cleaning array that intercepts raw JSON payloads. The system automatically extracts, sanitizes, and normalizes inputs (formatting variations in names, telephone routing keys, and country-specific tax rules).
* **Ledger Synchronization**: Pushes validated payloads into the Sage ERP ledger API to auto-generate a verified profile and trigger the tax invoice cycle in **under 60 seconds**.

### 3. Edge Case Debugging (What Broke & The Resilient Fix)
During a high-volume product release, the front-end funnel processed 45 major deals within a 10-minute window. This surge triggered a hard rate limit error on the accounting ledger's API endpoints, dropping payloads and generating duplicate transaction logs.

* **The Architecture Fix**: I refactored the pipeline to introduce an asynchronous **transaction queue layer** utilizing a custom cooling-off script.
* **The Optimization**: Re-engineered the payload logic to stream objects into a controlled queue buffer, releasing requests systematically at a safe, throttled rate of one request every 15 seconds. I also integrated a cryptographic unique hash key per contract ID—effectively filtering out and blocking duplicate payload triggers.

### 4. Measurable Engineering Outcomes
* **70% Manual Overhead Reduction**: Entirely removed manual spreadsheet tracking and data-entry handling across departments.
* **Speed-to-Lead Acceleration**: Reduced contract onboarding and billing latency from 48 hours to **under 60 seconds, 24/7/365**.
* **80%+ Database Accuracy**: Successfully cleansed legacy duplicate errors and locked down real-time data integrity.
---

## 🚀 Independent Deployment Details
* **Timezone Synchronization**: Full operational alignment across UK, EU, and US Eastern Time (EST) zones.
* **Execution Status**: Operates as an independent B2B contractor with high-speed internet, dedicated hardware isolation, and redundant power configurations locally.

