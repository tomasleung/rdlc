# Initiative 08 — Business Case Portfolio

**Status (2026-11-25):** 4 documents drafted, all in `BusinessCase/`. None yet reviewed or signed off by their intended audience (CIO/exec sponsors). This is not an RDLC OS pipeline initiative (no BRD, no confirmation gate) — it's a cross-cutting case-study/argument deliverable that draws on other initiatives' real artifacts as evidence.

## Subject

Make the case — to a CIO or executive audience deciding platform strategy — that a governed method plus a data team, not a platform purchase (MS Fabric, Snowflake, Qlik), is what turns raw operational data into trustworthy insight. Built after a real CIO statement implied business/ops teams could self-serve analysis given tooling alone; this portfolio argues that operational knowledge and analytical/data-product capability are two different things.

## Documents

1. **`BusinessCase/Foster/Business_Case_RDLC_OS_Engine_v0.1.html`** — first draft. Makes the case using this repo's own RDLC OS pipeline (`rdlc-grill-coach` → ... → `rdlc-mock-report-design`) as the worked "engine," evidenced by initiative 06's real Lindsay/Maggie KPI request. Superseded by v0.2 below (kept for traceability).
2. **`BusinessCase/Foster/Business_Case_RDLC_OS_Engine_v0.2.html`** — current version. Adds: "report vs. data product" framing, an explicit "this is human-in-the-loop AI, not agentic AI" section, a "minimal document set" framework (3 always-required + 4 scale-with-risk artifacts) replacing the original rigid 10-stage chain, and a developer-facing "Getting started" closing section.
3. **`BusinessCase/LiveCapacity/Business_Case_Live_Capacity_v0.1.html`** — a parallel case study for a different, already-completed, already-live BC SPCA product (Live Capacity), sourced faithfully from Kahlee Demers's original raw request and the real PPTX already used to present to RSPCA Victoria. Explicitly flagged as built with Microsoft Copilot custom assistants, not this repo's `rdlc-*` skills — same underlying method, independently reproduced on a different AI platform. Preserves the deck's own honesty labels (targets vs. achieved; one anecdotal, not formal, measurement example).
4. **`BusinessCase/LiveCapacity/Why_Data_Teams_Matter_v0.1.html`** — the portfolio's opening argument (not tied to one product). Argues platforms are necessary infrastructure, not a data strategy; distinguishes operational knowledge from analytical/data-product capability; names the data team as the bridge that turns raw data into a governed model; closes with "self-serve data, not raw data self-served." Evidence pulled from both documents 2 and 3 above — no invented examples. Meant to be read first, with the other two as worked proof.

## Standing notes

- All four documents share one house HTML format (cover/TOC/numbered sections, contrast boxes, quote-boxes, callouts) — see any one's `<style>` block as the authoritative template for a new one.
- Never overwrite a prior version — new version file, old one kept for traceability (same convention as Table Definitions).
- This portfolio is evidence-driven: every claim traces to a real request, a real finding, or a real document elsewhere in this repo. Don't let a future addition drift into invented examples.
- Not yet tracked here: any actual delivery of this portfolio to a CIO/exec audience, or feedback received. Update this file when that happens.
