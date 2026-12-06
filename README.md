## Simon Jini

CTO building business automation, native apps and AI systems end to end — architecture, code, and the production details most teams skip (retries, logging, monitoring, audit trails).

### What I do

Sole technical lead at MRC Group (lab equipment, ~30 people). In 6 months: 9 production automations plus a native Android app, saving roughly 1,000 hours/year — including an AI quote-generation pipeline (878 quotes, 74% zero-touch).

Several of these automations share one backbone (SAP Business One's DI API + Outlook) and cover the full customer lifecycle — marketing campaigns, quote creation, quote follow-up, service-call reminders, and AR collections:

![Automation suite overview](automation-suite-overview.png)

### Selected work

Clean-room samples recreating real production patterns I built, with fictional data — no company or customer information:

**Automation**
- **[agentic-quote-pipeline](https://github.com/simonjini1-a11y/agentic-quote-pipeline)** — agentic email-to-ERP automation pipeline (parsing, dedup, confidence routing, retries)
- **[email-campaign-engine](https://github.com/simonjini1-a11y/email-campaign-engine)** — multi-brand, multi-language campaign engine with UTM tracking, blacklist management and send-rate control
- **[erp-safe-batch-update](https://github.com/simonjini1-a11y/erp-safe-batch-update)** — safe bulk field update through a UI-automation surface (SHA-256 audit trail, dry-run mode, stale-row defense)
- **[ar-collections-reminder](https://github.com/simonjini1-a11y/ar-collections-reminder)** — AR collections automation (overdue-invoice detection, most-recent-PDF matching, skip-with-reason audit logging)
- **[warehouse-pickup-digitization](https://github.com/simonjini1-a11y/warehouse-pickup-digitization)** — tablet kiosk for digital goods-pickup sign-off (barcode scan, signature capture, signed PDF generation, SAP + document-filing sync)

**Websites**
- **[mrc-group.net](https://mrc-group.net)** — the live website I designed and built for MRC Group (English + Hebrew, WCAG 2.1 AA, Lighthouse mobile 96–99)
- **[avi-center-holon.com](https://avi-center-holon.com)** — independent freelance project: full site and ongoing SEO for a hardware store in Holon (Hebrew + Russian)

### Stack

Python · Kotlin & Jetpack Compose · SAP · REST APIs · LLM APIs · Claude Code (agentic development) · Bluetooth/BLE

### Background

No CS degree — M.Sc. Biochemistry (Weizmann Institute of Science) and five years in pharma/medtech QC before this. That background means I test before I trust, and document why something works, not just that it ran once.

### Elsewhere

- LinkedIn: [linkedin.com/in/simonjini](https://www.linkedin.com/in/simonjini)
