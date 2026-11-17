<a href="https://aka-khannaji.github.io">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img alt="Satyam K Khanna, Full Stack Developer: FastAPI, Laravel, Next.js, LLM systems" src="./assets/header-light.svg" width="100%">
</picture>
</a>

<p align="center"><a href="https://aka-khannaji.github.io"><b>Portfolio</b></a> &nbsp;·&nbsp; <a href="mailto:mrsatyamkhanna@gmail.com"><b>mrsatyamkhanna@gmail.com</b></a></p>

I build production web platforms end to end, from PostgreSQL schemas and FastAPI or Laravel services to the Next.js screens people use every day. 4+ years in, currently lead developer on a hiring platform (ATS/HRIS) and a procurement platform, and I built the company's LLM interview-grading service and its e-signature service on my own.

- **Backend:** REST API design, SSO and permission-based RBAC, background jobs, signed webhooks, audit-ready document workflows
- **Frontend:** Next.js and React apps with 70+ pages, Tailwind design systems, complex multi-step forms
- **AI:** Whisper transcription, LLM grading against rubrics with model failover, resume scoring with OCR, an OpenAI-assisted CRM in progress

## What I'm shipping

<p>
<a href="https://aka-khannaji.github.io#hiring"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/project-hiring-dark.svg">
  <img alt="Hiring Platform: Hiring-to-onboarding platform: JWT + SSO auth, permission-based RBAC, OTP e-signature with SHA-256 tamper evidence, PDF/A-3b offer letters, AI resume scoring with OCR." src="./assets/project-hiring-light.svg" width="49%">
</picture></a>
<a href="https://aka-khannaji.github.io#procurement"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/project-procurement-dark.svg">
  <img alt="Procurement Platform: Purchase-request-to-invoice workflow with nested approval rules, automated PDF quote parsing, GST purchase orders, e-signed vendor NDAs and a hash-chained audit trail." src="./assets/project-procurement-light.svg" width="49%">
</picture></a>
</p>
<p>
<a href="https://aka-khannaji.github.io#ai-grader"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/project-ai-grader-dark.svg">
  <img alt="AI Interview Grader: Transcribes recorded interview answers with Whisper and grades them against HR rubrics. Model failover, prompt-injection safeguards, retried webhooks, Docker." src="./assets/project-ai-grader-light.svg" width="49%">
</picture></a>
<a href="https://aka-khannaji.github.io#e-signature"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/project-e-signature-dark.svg">
  <img alt="E-Signature Service: Standalone e-signature service: OTP-verified signing, sequential signer routing, PDF template builder, approval workflow and a tamper-evident audit log." src="./assets/project-e-signature-light.svg" width="49%">
</picture></a>
</p>
<p>
<a href="https://aka-khannaji.github.io#hrms-crm"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/project-hrms-crm-dark.svg">
  <img alt="HRMS &amp; AI CRM: Modules in a large design-services portal: leave, comp-off, attendance, overtime, shift rosters, payroll export, payslips and exit settlement, plus an AI-assisted CRM." src="./assets/project-hrms-crm-light.svg" width="49%">
</picture></a>
<a href="https://aka-khannaji.github.io#service-desk"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/project-service-desk-dark.svg">
  <img alt="Service Desk: Integration APIs with API-key auth and idempotent ticket and QR visitor-pass creation, plus a Tailwind design system for the ticketing UI." src="./assets/project-service-desk-light.svg" width="49%">
</picture></a>
</p>

## Real screens

<p>
<a href="https://aka-khannaji.github.io#hiring"><img src="./assets/screens/hiring-pipeline-board.webp" alt="Hiring platform: pipeline board" width="49%"></a>
<a href="https://aka-khannaji.github.io#procurement"><img src="./assets/screens/procurement-purchase-order.webp" alt="Procurement platform: GST purchase order" width="49%"></a>
<a href="https://aka-khannaji.github.io#e-signature"><img src="./assets/screens/e-signature-adopt.webp" alt="E-signature service: signer adopts a signature" width="49%"></a>
<a href="https://aka-khannaji.github.io#hrms-crm"><img src="./assets/screens/crm-pipeline.webp" alt="AI-assisted CRM: deal pipeline" width="49%"></a>
</p>

<sub>Captured from local demo instances of each app with fictional people and companies. The portfolio steps through ~100 of them, flow by flow.</sub>

## Commit history

Most of my work lives in private company repositories, so it doesn't show on this profile's contribution graph. These charts are generated from the local git history of those repos: only dates and counts, no code or commit messages.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/activity-dark.svg">
  <img alt="Commit history: 400 commits across 6 private repos since Jun 24, 2026" src="./assets/activity-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/breakdown-dark.svg">
  <img alt="Commits by repository, lines changed by language, and commits by hour" src="./assets/breakdown-light.svg" width="100%">
</picture>

## AI work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ai-pipeline-dark.svg">
  <img alt="AI grading pipeline: portal to async API, Whisper transcription, LLM rubric grading with failover, HMAC-signed webhook back to the portal" src="./assets/ai-pipeline-light.svg" width="100%">
</picture>

The grading engine takes a recorded interview answer, returns `202 Accepted` right away and works in the background: it validates the audio, splits files over 24 MB, transcribes the chunks in parallel with Whisper, then grades the transcript against the HR rubric with an LLM held to a strict JSON schema. If a model fails it falls over to the next one (Groq, Llama 3.3, then a self-hosted Ollama model). The result goes back to the portal as an HMAC-signed webhook with retries.

## Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg">
  <img alt="Tech stack: Python, FastAPI, PHP, Laravel, Node.js, React, Next.js, TypeScript, PostgreSQL, MySQL, Redis, AWS, Docker, OpenAI, Groq, Whisper, Ollama" src="./assets/stack-light.svg" width="100%">
</picture>

## Experience

| Role | Company | When |
| --- | --- | --- |
| Full Stack Developer | BinatedIn Pvt. Ltd. | Jun 2026 – now |
| Full Stack Developer | eZevar Pvt. Ltd. (Zevar Jewellery), Bilaspur | Sep 2024 – Jun 2026 |
| Full Stack Developer | Tractorgyan (Rapsa Technologies), Gwalior | Aug 2023 – Jun 2024 |
| Laravel Developer | Softwebian Technologies, Bilaspur | Jan 2022 – Jun 2023 |

BCA, SBR College, Bilaspur (2023) · Scaler Academy: Node.js, Python for Data Science, React eCommerce

<details>
<summary><b>How this profile is built</b></summary>

Every image above is an SVG rendered by a small Node script from my local repositories. `collect-commits.mjs` runs `git log --numstat` over each repo filtered to my author emails, then keeps only aggregates: commits per day, lines per language, commit types and hours. `render-github-assets.mjs` turns that JSON into light and dark SVGs and writes this README. No third-party stats service is involved, so nothing here breaks when one rate-limits.

</details>

<sub>Stats last generated Nov 16, 2026.</sub>
