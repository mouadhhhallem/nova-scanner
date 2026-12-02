# NOVA Roadmap

NOVA is at the very start. Pick anything below and open an issue to claim it.

## Scanner depth
- Unpack RAR and 7z safely (with expansion limits)
- Decode APK manifests and permissions (static only)
- Mach-O and ELF header analysers
- More YARA-X rules and test fixtures
- Better PDF object-stream parsing

## Message scanner
- More languages for OCR and wording rules (Arabic, French, Spanish...)
- More scam categories and regional patterns
- QR code extraction from screenshots

## Link scanner
- Better homoglyph and brand impersonation detection
- Certificate transparency checks
- Export report as JSON/PDF

## Product and UX
- Dark/light themes, accessibility audit, i18n
- Scan history (local only, opt-in)
- Browser extension
- CLI (`nova scan <url|file>`)

## Quality
- More tests and fixtures, CI on every PR, coverage reports
- Docker image and docs for self-hosting
