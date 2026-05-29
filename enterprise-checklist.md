# Enterprise AI Browser Deployment Checklist — 2026

> Structured for IT teams and CISOs preparing deployments ahead of the **August 2026 EU AI Act compliance deadline**. Based on the security analysis at [aidevdayindia.org](https://aidevdayindia.org/blogs/ai-browser-wars-atlas-comet-dia/ai-browser-enterprise-security.html).
>
> **Context:** According to an AGAT Software survey cited by Vectra AI (2026), 88% of organizations reported confirmed or suspected AI agent security incidents within the past year. In healthcare, that figure is 92.7%. On February 13, 2026, OpenAI confirmed that prompt injection in agentic browsers "may never be fully patched."

---

## Phase 1 — Shadow Deployment Audit

- [ ] **1.1** Run endpoint inventory scans to identify any installations of ChatGPT Atlas, Perplexity Comet, Opera Neon, Dia Browser, or Brave Leo on corporate endpoints
- [ ] **1.2** Check corporate SSO logs for employee authentication into AI browser platforms using organizational credentials
- [ ] **1.3** Review SaaS access logs for AI browser user agents (Atlas, Comet) accessing internal dashboards
- [ ] **1.4** Identify all departments where AI browser usage has been observed — prioritize finance, legal, and HR for immediate policy enforcement
- [ ] **1.5** Establish a formal approved-list (allow-list) for any AI browsers that pass your security review process

---

## Phase 2 — Memory & Data Retention Controls

- [ ] **2.1** For ChatGPT Atlas: enforce Lockdown Mode deployment via endpoint management policy (disables persistent memory + requires confirmation for autonomous actions)
- [ ] **2.2** For Perplexity Comet: enforce "Session-Only" memory setting via account policy — prevents default behavioral profile from feeding ad partnerships
- [ ] **2.3** Document which browsers are routing inference through which geographic regions: Perplexity = US-based infrastructure; Opera Neon = multi-jurisdiction model routing
- [ ] **2.4** For regulated industries (healthcare, finance): evaluate Dia Browser's on-device inference as the compliant default — it processes sensitive data locally without external API calls
- [ ] **2.5** Conduct a GDPR right-to-be-forgotten audit: document how each deployed browser handles user data deletion requests given cross-session memory architectures
- [ ] **2.6** Establish a data retention schedule for any AI browser that maintains cloud-based session logs

---

## Phase 3 — Prompt Injection Mitigation

- [ ] **3.1** Brief your security team on the indirect prompt injection threat vector: malicious instructions hidden in PDFs, webpages, or emails that hijack autonomous browser actions
- [ ] **3.2** Restrict AI browser access to internal financial systems, HR platforms, and code repositories until prompt injection mitigation architecture is in place
- [ ] **3.3** For Atlas deployments: verify Lockdown Mode is active — it requires explicit user confirmation before file modification, message sending, or authenticated account access
- [ ] **3.4** Establish a policy prohibiting AI browser use when accessing documents from unverified external vendors (PDFs, links in cold emails, etc.)
- [ ] **3.5** Evaluate browser isolation architectures that can inspect model API call payloads in real-time — standard endpoint protection does not cover agentic data movement
- [ ] **3.6** Flag any agentic browser deployment for security architecture review if CVSS context exceeds 9.0 (Vectra AI has assigned 9.3–9.8 to similar agentic tools)

---

## Phase 4 — DLP (Data Loss Prevention) Framework Update

- [ ] **4.1** Audit your current DLP ruleset — standard DLP monitors file uploads and text pasting, not AI API payloads; it will not flag agentic data exfiltration
- [ ] **4.2** Update DLP tools to inspect outbound API calls from the browser to LLM provider endpoints (OpenAI, Perplexity, Opera's model providers)
- [ ] **4.3** Implement controls to detect when AI browser inference layers are processing content from confidential internal documents
- [ ] **4.4** Test DLP coverage with a simulated agentic task: ask an AI browser to summarize a confidential internal document and verify whether DLP triggers an alert
- [ ] **4.5** Document which DLP gaps remain unresolved pending vendor tooling improvements

---

## Phase 5 — Policy Documentation (EU AI Act, August 2026)

- [ ] **5.1** Conduct formal risk assessments for each AI browser deployed in business contexts — required by the August 2026 EU AI Act mandate
- [ ] **5.2** Document the specific agentic capabilities of each deployed browser: task automation scope, memory retention, and data processing locations
- [ ] **5.3** Assign risk classifications to each browser by department and data sensitivity level
- [ ] **5.4** Establish a formal procurement process for AI browsers — remove shadow deployment pathways that bypass IT
- [ ] **5.5** Create a written AI browser acceptable use policy covering: permitted use cases, prohibited content types, and user confirmation requirements for autonomous actions
- [ ] **5.6** Brief department heads and legal teams on the February 13, 2026 OpenAI admission regarding unpatchable prompt injection — this is a material risk disclosure issue

---

## Phase 6 — Ongoing Monitoring

- [ ] **6.1** Schedule quarterly security reviews of AI browser vendor policies (memory retention, data sharing agreements change frequently)
- [ ] **6.2** Subscribe to security advisories from OpenAI, Perplexity, and Opera for agentic vulnerability disclosures
- [ ] **6.3** Re-run the shadow deployment audit (Phase 1) quarterly — new AI tools are released continuously
- [ ] **6.4** Track the ChatGPT Atlas Windows superapp timeline — when it ships, it will request read/write access to local Windows directories; prepare security policies before deployment
- [ ] **6.5** Reassess Dia Browser and Opera Neon as lower-risk alternatives if Atlas or Comet prompt injection incidents are reported internally

---

## Browser Risk Summary for Policy Documentation

| Browser | Prompt Injection Risk | Memory Default | EU AI Act Compliance Risk | Recommended Policy |
|---|---|---|---|---|
| ChatGPT Atlas | High | Persistent (off in Lockdown Mode) | High | Lockdown Mode mandatory; macOS only currently |
| Perplexity Comet | Moderate | Persistent (ad-sharing by default) | High | Session-Only mode mandatory; audit data sovereignty |
| Dia Browser | Low | None (on-device) | Low | Approved for regulated-industry workloads |
| Opera Neon | Moderate | Session-based | Moderate | Audit model routing geography |
| Brave Leo | Low | Minimal | Low | Acceptable for basic browsing + single-tab summaries |

---

## Useful References

- [Full CISO Analysis: Enterprise AI Browser Risks](https://aidevdayindia.org/blogs/ai-browser-wars-atlas-comet-dia/ai-browser-enterprise-security.html)
- [Prompt Injection Deep-Dive](https://aidevdayindia.org/blogs/ai-browser-wars-atlas-comet-dia/ai-browser-prompt-injection-risk.html)
- [Memory & Privacy Architecture](https://aidevdayindia.org/blogs/ai-browser-wars-atlas-comet-dia/ai-browser-memory-privacy-concerns.html)
- [Dia Browser: Privacy-First Option for Regulated Industries](https://aidevdayindia.org/blogs/ai-browser-wars-atlas-comet-dia/dia-browser-review.html)
- OWASP LLM Top 10 (prompt injection = #1 vulnerability)
- Vectra AI research: 84% agentic attack success rate (2025–2026 controlled tests)
- AGAT Software survey cited by Vectra AI: 88% of organizations with AI agent incidents

---

*This checklist is maintained quarterly. Open an issue in the repository if items require updating.*
