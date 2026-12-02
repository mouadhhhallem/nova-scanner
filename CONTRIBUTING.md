# Contributing to NOVA

Thanks for helping! NOVA is young, so there is a lot of room for impact, and small PRs are very welcome.

## Ways to help (no deep expertise needed)

- Add a phishing/scam wording pattern to the message scanner, with a test.
- Add a YARA rule or a test fixture.
- Improve UI copy, accessibility, or mobile layout.
- Fix typos or improve docs.
- Report false positives and false negatives (use the issue templates).

## Setup

```bash
git clone https://github.com/<you>/nova-scanner.git
cd nova-scanner
npm install
npm test
npm run dev:full
```

## Workflow

1. Find or open an issue, and comment so others know you are on it.
2. Create a branch: `git checkout -b fix/short-description`.
3. Keep the change small and focused (one idea per PR).
4. Add or update tests in `server/test/` for any scanner change.
5. Run `npm test` and `npm run build`.
6. Open a PR using the template. Link the issue (`Closes #123`).

## Commit messages

Use short imperative messages, e.g. `fix: normalise leetspeak in OTP detection`.

## Ground rules for a security tool

- **Never execute** uploaded or fetched content. Static analysis only.
- Keep SSRF protections intact on every outbound request.
- Use only synthetic fixtures. Never commit real malware, real phishing kits or real personal data. The EICAR test string is fine.
- Verdicts must come from evidence. A clean reputation result must never erase local indicators.
- Weak signals must not become scary warnings on their own (avoid false positives).
- Never commit API keys.

## Code of conduct

Be kind and constructive. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
