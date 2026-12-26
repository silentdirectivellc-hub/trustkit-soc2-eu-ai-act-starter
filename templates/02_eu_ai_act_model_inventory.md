# AI Model & Sub-Processor Inventory Register

> **Independent Operational Readiness Notice (16 CFR § 461.2):** This template is an independent
> operational documentation starter published by Silent Directive LLC. Silent Directive LLC is
> **not** a law firm, CPA firm, AICPA-accredited audit firm, or government/regulatory agency.
> Nothing in this document constitutes legal advice, tax advice, or official SOC 2, EU AI Act,
> WCAG 2.2, or HIPAA certification. Have qualified legal counsel and an independent auditor review
> your completed policies before relying on them in customer contracts or regulatory filings.


## Document Control

| Field | Value |
| :--- | :--- |
| Document ID | TK-EUAI-04 |
| Version | 1.0 |
| Framework Alignment | Regulation (EU) 2024/1689 (EU AI Act) Art. 11, Art. 12, Art. 53, Annex IV; SOC 2 CC9.2 |
| Inventory Owner | `[CTO / AI Governance Lead]` |
| Review Cadence | Quarterly & upon every model/provider change |
| Effective Date | `[YYYY-MM-DD]` |

## 1. Purpose

Enterprise security questionnaires and EU AI Act technical documentation require an accurate, version-pinned inventory of every AI model, inference API, vector store, and fine-tuning dataset used across `[Company Name]`. Shadow AI tools not listed in this register are prohibited for Confidential or customer data.

## 2. Production Model & API Inventory Table

| Model Entry ID | Internal Feature | Provider & Model Version | Hosting Region | Data Sent to Provider | Training Opt-Out / ZDR | DPA Executed | Fallback / Kill Switch |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `MOD-001` | `[Support Triage]` | `[Provider A / model-x-2026-09]` | `[EU / US]` | Support ticket body (PII redacted) | Zero-Data-Retention API | `[YYYY-MM-DD]` | Manual queue (`FF_TRIAGE=0`) |
| `MOD-002` | `[Doc Classifier]` | `[Provider B / model-y-v2]` | `[US-West]` | Scoped document excerpts | Enterprise API (no training) | `[YYYY-MM-DD]` | Rule-based regex fallback |
| `MOD-003` | `[Embeddings]` | `[Self-hosted / OSS Model]` | `[OVH / AWS VPC]` | Internal KB chunks | Self-hosted (no third-party egress) | N/A (Internal) | Keyword search fallback |

## 3. Prohibited Shadow-AI Rule

Workforce members may **NOT** paste customer data, source code, credentials, or Tier 1/Tier 2 confidential documents into consumer/free AI web interfaces that permit training on user prompts. Only approved workspace accounts listed in Section 2 with contractual training opt-out may process internal or customer inputs.

## 4. Model Lifecycle & Evaluation Record

Before promoting a new model or upgrading a model snapshot (e.g., `v1` -> `v2`) into production:
1. **Pin Exact Model Version:** Avoid unpinned rolling aliases in regulated or deterministic workflows.
2. **Pre-Release Evaluation Suite:** Run a fixed benchmark of >= 30 representative prompts (including edge cases, prompt-injection attempts, and out-of-scope questions) and archive pass rate vs prior model version.
3. **Privacy & Egress Review:** Verify PII redaction filters, retention window (`0–30 days`), and sub-processor disclosure updates (30-day customer notice if required by DPA).
4. **Incident & Drift Monitoring:** Track weekly latency, refusal/error rates, guardrail trip counts, and user-flagged inaccuracy reports.

## 5. Dataset & Fine-Tuning Lineage (If Applicable)

If `[Company Name]` fine-tunes weights or maintains RAG corpora, record for each dataset:
- `dataset_id` & storage location
- Lawful source & license / customer consent basis
- PII scrubbing method applied prior to indexing or training
- Retention schedule & customer deletion propagation SLA (<= 30 days on erasure request)

## 6. Audit & Procurement Evidence Checklist

- [ ] Up-to-date Model Inventory Table reconciled quarterly against cloud billing and API key inventory.
- [ ] Written vendor documentation confirming API inputs are excluded from foundation-model training.
- [ ] Pre-release benchmark evaluation logs archived for each production model version change.
- [ ] Public sub-processor list aligned with active Tier 1 AI inference vendors.
