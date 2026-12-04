# Lucas Utreras Acevedo

**Computer Engineering at UCF (B.S. expected May 2028) · Software Engineer at WWCARGO**

I build software that runs with nobody watching and real money on the line. On the side I put Claude on small screens: smart glasses today, a graphing calculator next. Each project below links to a public repository. The WWCARGO production code is private, so that link is a case study with runnable samples; the others link to the full source. Looking for a software engineering internship for summer 2027.

Orlando, FL · [LinkedIn](https://www.linkedin.com/in/lucas-utreras-acevedo) · lucas@noctix.dev · [noctix.dev](https://noctix.dev)

---

## Work

### [WWCARGO billing platform](https://github.com/Lutreras333/wwcargo-billing-platform) · Python · in production

[![samples](https://github.com/Lutreras333/wwcargo-billing-platform/actions/workflows/samples.yml/badge.svg)](https://github.com/Lutreras333/wwcargo-billing-platform/actions/workflows/samples.yml)

I am the sole designer, builder and operator of an air-cargo company's billing system. Twice a day, unattended, it picks up each new flight from the tracking platform, rebuilds the shipment manifest, keeps the company's books in Google Sheets, e-mails client invoices and books vendor bills in QuickBooks. It replaced hours of daily manual bookkeeping.

<a href="https://github.com/Lutreras333/wwcargo-billing-platform">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Lutreras333/wwcargo-billing-platform/main/docs/img/pipeline-dark.svg">
  <img alt="Diagram of the billing system: three feeds enter one deterministic script that the OS scheduler fires twice a day. It runs five stages in order: Detect, Ingest, Book, Verify, Bill. Book writes Google Sheets, Verify reads it back, Bill posts to QuickBooks Online. A flight that fails a check is held and nothing is sent. Each run reports by e-mail with one of three subject lines." src="https://raw.githubusercontent.com/Lutreras333/wwcargo-billing-platform/main/docs/img/pipeline-light.svg" width="880">
</picture>
</a>

- **909 client invoices** created and e-mailed with no person involved between 7 Oct and 17 Nov 2026, up to 105 in one cycle
- **26 client companies**, six figures of billing a month
- **1,260 automated tests** (December 2026): all of them run in a pre-push hook, and GitHub Actions re-runs 1,255 of them on every push (the other 5 need real client files or a PDF library the CI image does not carry); the codebase is over 100 Python modules
- **A deterministic money path.** An invoice goes out unattended only after its flight re-verifies against the source documents; anything that does not reconcile is held and reported. Inside the cycle the only model call reads scanned air waybills, and what it reads is cross-checked against the flight manifest.

The production code is private because it holds client and pricing data. The linked repository is the public case study: the architecture, four engineering write-ups, and runnable samples on fictional data.

### [NOCTIX Engine](https://github.com/Lutreras333/noctix-engine) · Python 3.13

[![ci](https://github.com/Lutreras333/noctix-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Lutreras333/noctix-engine/actions/workflows/ci.yml)

A read-only reconciliation engine. Its first slice is a three-way trust-account reconciliation for law firms: bank statement, firm trust journal and client ledgers, ingested from CSV and PDF and matched to the cent. It is the core of [NOCTIX](https://noctix.dev), my pre-launch software studio, and every fixture in it is synthetic.

- **209 passing tests** (Hypothesis property tests, golden snapshots) and `pyright --strict` at 0 errors
- **Decimal-only money, enforced mechanically.** An AST gate fails the build on any float literal, `float()`, `round()`, bare `/` or float annotation in seven money-handling namespaces.
- **Every run is auditable.** An append-only, SHA-256 hash-chained event record detects after-the-fact edits and truncation.

### [G2 Assistant](https://github.com/Lutreras333/g2-assistant) · TypeScript

[![ci](https://github.com/Lutreras333/g2-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/Lutreras333/g2-assistant/actions/workflows/ci.yml)

A voice assistant for Even Realities G2 smart glasses: hold to talk, read Claude's answer on the lens, page through it with the ring, translate a photographed sign. Published to Even Hub beta; I use it on my own G2.

- **171 passing tests** in 10 test files over 13 source modules, strict TypeScript
- Answers are parsed mid-stream from partial JSON, paged with Even's font-metrics library, and graphs are drawn on a phone canvas and sent as two image tiles for the 16-shade display

## In progress

### [TI-84 Claude Client](https://github.com/Lutreras333/ti84-claude-client) · C, ESP32

Claude on a TI-84 Plus CE graphing calculator, through an ESP32 board. A C program for the calculator (USB host, chat UI) talks to ESP32 firmware (Wi-Fi, streaming over TLS) over a 115200-baud serial protocol I designed, with replies framed by STX/ETX bytes and errors and token usage reported out of band. The code is written. The calculator program has not been compiled or run yet, and nothing runs end to end.

---

## How I work

- **Verify before money moves.** A number that does not reconcile is parked and reported, never sent.
- **Deterministic core, AI at the edges.** Models read documents and answer questions. They do not decide what gets billed.
- **Open about the tools.** I build with an AI pair-programmer (Claude Code). The architecture and the rules each system enforces are mine. Ask me why any part is built the way it is.

## Toolbox

- **Languages:** Python · TypeScript / JavaScript · C · SQL (basic)
- **Testing and tools:** pytest · Hypothesis · pyright · Vitest · GitHub Actions CI · Git
- **Systems and APIs:** REST APIs with OAuth (QuickBooks Online, Google Sheets, Gmail) · PDF parsing · Windows Server administration · ESP32 / Arduino
- **Spoken:** English · Spanish (bilingual)
