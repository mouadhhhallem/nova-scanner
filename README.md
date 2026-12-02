# NOVA

**An open-source link, file and message scanner.** React frontend, real Node.js analysis backend, YARA-X rules, deterministic static analysis. No AI API key needed, nothing executed.

> NOVA is early (roughly 2% of the vision). **Contributors are very welcome.** See [CONTRIBUTING.md](CONTRIBUTING.md), the [roadmap](ROADMAP.md) and the issues labelled [`good first issue`](../../issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22). Your first PR can be 5 minutes of work.

Every scanner shows a three-dot identity indicator (green: no indicators, yellow: unverified or mixed, red: dangerous), and every verdict comes from evidence produced by the backend.

## Quick start

```bash
npm install
npm run dev:full   # API on 127.0.0.1:8787 + Vite on 127.0.0.1:5173
```

Open http://127.0.0.1:5173. Vite proxies `/api` to the scanner API.

| Script | Purpose |
|---|---|
| `npm run dev` | Frontend only (API must run separately) |
| `npm run server` | Scanner API only |
| `npm run build` | Typecheck and build the frontend into `dist/` |
| `npm start` | Serve built frontend and API from port 8787 |
| `npm test` | Run the scanner test suite |

## Project layout

```
src/                     React frontend
server/src/              Scanner API (Node.js, no framework)
server/rules/nova.yar    YARA-X rules bundled with NOVA
server/test/             Automated tests
server/test-support/     Synthetic fixtures used by the tests
scripts/dev.mjs          Runs the API and Vite together
```

## What each scanner does

**Link scanner:** URL validation and normalisation, DNS investigation (A, AAAA, MX, NS, TXT, CNAME, SPF, DMARC), SSRF-safe retrieval (IP pinning, manual redirects re-validated at every hop, size/time caps), HTML inspection (never rendered), static JavaScript analysis (never executed), redirect and TLS evidence, URL/domain intelligence (typosquats, shorteners, punycode, brand impersonation), optional threat intelligence.

**File scanner:** extension allow-list, 100 MiB cap, SHA-256/SHA-1/MD5, entropy, magic-byte container detection, bundled YARA-X rules (WebAssembly, 5 s timeout), and type-specific analysers for PE, PDF, ZIP/OOXML, APK/IPA, OLE/RTF, images, scripts and text. Optional hash lookup. Uploads are staged temporarily and removed after the scan.

**Message scanner:** deterministic wording, link and domain rules over pasted text or OCR'd screenshots (local Tesseract). Detects urgency, credential/OTP requests, payment demands, parcel and toll scams, tech-support scams, seed-phrase requests and more. Defanged links (`hxxp`, `[.]`) are handled, and leetspeak is normalised.

## Verdict policy

- **threat**: strong local evidence or a positive reputation hit.
- **suspicious**: multiple indicators, or a suspicious reputation result.
- **safe**: local inspection completed with zero indicators. This means "no known threat detected", never "reputation verified".
- **unknown**: scan incomplete, content unreadable, or only weak indicators.

A provider's clean result can never erase local indicators, and a malicious result always escalates. This is enforced in code (`resolveVerifiedSeverity`) and covered by tests.

## API

| Method | Path | Body |
|---|---|---|
| GET | `/api/health` | none |
| POST | `/api/scan/link` | JSON `{ "url": "..." }` |
| POST | `/api/scan/file` | multipart, field `file` |
| POST | `/api/scan/message` | multipart, fields `message` and/or `screenshot` |

Errors use a stable shape: `{ "error": { "code", "message", "details", "requestId" } }`.

## Configuration

Create a git-ignored `.env` in the project root. All keys are optional.

```
VIRUSTOTAL_API_KEY=
GOOGLE_SAFE_BROWSING_API_KEY=
URLHAUS_AUTH_KEY=
```

`NOVA_HOST` (127.0.0.1), `NOVA_PORT` (8787), `NOVA_CORS_ORIGINS`, `NOVA_RATE_LIMIT` (30/min), `NOVA_ALLOW_PRIVATE_TARGETS` (test-only, off). Never commit provider secrets or put them in frontend variables.

Free public feeds used: OpenPhish community feed and Phishing.Database (MIT; credit: Mitchell Krog, Nissar Chababy and contributors).

## Security model and known limits

NOVA never executes, emulates or sandboxes uploaded content. SSRF protection applies to every outbound request. Static analysis cannot prove a file harmless. APK/IPA checks are structural only. RAR/7z are recognised but not unpacked. OCR is English-only. These gaps are great contribution targets, see the [roadmap](ROADMAP.md).

## Contributing

1. Pick an issue (start with `good first issue`) and comment "I'll take this".
2. Fork, branch, make a small focused change, run `npm test`.
3. Open a PR. We aim to review fast.

Full guide: [CONTRIBUTING.md](CONTRIBUTING.md). Found a vulnerability? See [SECURITY.md](SECURITY.md).

## License

MIT, see [LICENSE](LICENSE).
