# Eduardo Camarillo — Noir-0x63

**Application Security Researcher** investigating failures in **authorization**, **business logic**, and **applied cryptography** through source review, adversarial modeling, and targeted verification.

Portfolio, full reports & contact: **[noir0x63.org](https://noir0x63.org)**

---

### AppSec Assessments & Public Disclosures

- **Cwtch (2026):** Security issues in a Tor-based messenger — credited in the `1.17.2` security release (contact permissions and DoS paths in experimental features).
- **StealthRelay (2026):** IPv4-mapped IPv6 relay policy bypass and claim-page exposure on the health listener — addressed in `v0.5.3`.
- **PrivacyNotes.app (2026):** Independent client security assessment across the public web client, shared cryptography package, and Tauri shell.
- **Phase Console (`GHSA-68r4-53vq-4fqm`):** Unauthenticated server-side request flaw in the GitHub OAuth callback trust boundary, followed by corrective PR and regression tests.
- **Selected Reviews:** **CoinPay** (settlement validation & custody-key handling), **ThreatCrush** (RLS policies, SSRF & daemon module boundary), **QryptChat** (participant authorization & Supabase RLS), **rssamplifier** (stored XSS & upstream API limits), **Project PUX** (plan-assignment RPCs, password-reset binding & desktop distribution).

### Incident Response & Research

- **AmEx Phishing Operation (2026):** Defensive reconstruction of delivery chain, kit collection, infrastructure layers, and response actions.
- **ScreenConnect Phishing Delivery (2026):** Disclosure record on an IFFOC-linked ScreenConnect access attempt, infrastructure, and detection guidance.

---

### Engineering & Local-First Systems

- **[Omega](https://github.com/Noir-0x63/Omega):** Ephemeral E2EE relay over Tor (`AES-256-GCM` / `ECDH`).
- **[cohort](https://github.com/Noir-0x63/cohort):** E2EE collaborative study platform (`TypeScript`).
- **[reverie](https://github.com/Noir-0x63/reverie):** Local-first interactive fiction & AI roleplay desktop studio (`Rust` / `Tauri 2`).
- **[codex-desktop-ui](https://github.com/Noir-0x63/codex-desktop-ui):** Native desktop interface for Codex App Server (`Tauri 2` / `Svelte` / `Rust`).
- **[browser-ai-studio](https://github.com/Noir-0x63/browser-ai-studio):** Client-side AI workspace running in the browser via Pyodide (`WASM`).
