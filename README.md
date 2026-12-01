# Christopher S. Krafcky

Infrastructure, unified communications, and information security engineer in the New York City area. I build tools that remove repetitive work, and I secure and measure what I build.

[LinkedIn](https://www.linkedin.com/in/christopher-krafcky/) · [krafcky.com](https://www.krafcky.com)

## Projects

### krafcky.com
A production website for my books, woodworking commissions, and narration. I designed, deployed, secured, and monitor it end to end.

**Architecture**
- Next.js site and server routes on **Azure Static Web Apps**, deployed automatically from GitHub through **GitHub Actions**
- Three **Azure Logic Apps** deliver contact messages, commission requests, and free PDF emails through managed **Office 365 and Outlook** connections
- Two **Cloudflare Workers** with **D1** databases run the reader list sign-up and a shared rate-limiting service
- Domain and DNS on GoDaddy, with both Azure and Cloudflare on pay-as-you-go plans

```mermaid
flowchart LR
  V[Visitor] --> D[GoDaddy DNS] --> S[Azure Static Web App<br/>Next.js site + server routes]
  S -->|verifies| T[Cloudflare Turnstile]
  S -->|contact, commission| L[3 Logic Apps] --> O[Office 365 + Outlook]
  S -->|5 per 15 min check| RL[Rate-limit Worker] --> DB1[(D1)]
  V -->|reader list sign-up| RW[Reader List Worker] --> DB2[(D1)]
```

**Security built into the forms**
- Cloudflare Turnstile bot checks, verified on the server and bound to each form
- Rate limiting on commission requests (5 per 15 minutes per visitor), using salted hashes so IP addresses are never stored
- Uploaded images checked by their real file type, not just the extension, with size and count limits
- Hidden honeypot fields, origin checks, and length limits on every field
- Signed, expiring download links for the free PDF, which is kept out of the public folder
- Admin page protected by signed, time-limited sessions with constant-time password checks
- All keys and webhook URLs kept in platform settings and GitHub Secrets, never in code

**Security review (November 2026)**

I scanned my own site, fixed what I found, and verified the results.

| | Before | After |
|---|---|---|
| Security headers ([securityheaders.com](https://securityheaders.com)) | D | A |
| SSL/TLS ([SSL Labs](https://www.ssllabs.com/ssltest/)) | A+ | A+ |
| Content Security Policy | None | Enforced, after testing in report-only mode |
| Server software disclosed | Next.js | Hidden |
| Old webhook key in repository history | Exposed | Rotated |

**Monitoring**
- Google Analytics 4 with custom events for form starts, reader list sign-ups, audio plays, and scroll depth, with Google Signals and ad personalization turned off
- Google Search Console tracking indexing and search performance across 29 indexed pages

### Document Read Aloud
A Windows accessibility app I built to listen to long textbooks while following along on screen. It reads PDF, Word, and text files aloud with neural voices and highlights each word as it is spoken.

**Result:** 34 minutes of continuous narration with zero buffer interruptions, down from six in earlier testing.

**How it works**
- Python and Tkinter desktop app; PyMuPDF for PDFs and a native parser for Word files, with all document parsing done locally
- Neural text-to-speech with word-timing data for synchronized word, sentence, or paragraph highlighting
- A producer-consumer audio queue that buffers by seconds of ready audio, with three modes (Quick Start, Balanced, Continuous)
- Automatic retries with exponential backoff (2, 4, 8, 16 seconds); audio already prepared is kept if a later request fails
- Built-in diagnostics logging startup time, speech generation, buffer waits, memory, and temporary storage, without logging document text
- Packaged as a standalone Windows executable with PyInstaller and an Inno Setup installer, verified with offline smoke tests

**How I built it:** I defined the requirements, tested each version against real textbooks, diagnosed failures with the performance logs, and made the acceptance decisions. ChatGPT assisted with implementation and debugging.

**Next step:** Move narration to Azure AI Speech, Microsoft's official service, in place of the unofficial Edge interface the current version uses.

**[Watch the demo](https://youtu.be/8IdIVTI0U4w)**

### In progress
Write-ups coming soon for two more tools: a **resume builder** that scores my fit for a job description and generates a tailored, ATS-friendly resume and cover letter, and an **automated job finder** that checks public job boards and company career sites, ranks openings against my experience, and outputs an Excel shortlist.

---
Some repositories are private. I'm happy to walk through the code on a call.
