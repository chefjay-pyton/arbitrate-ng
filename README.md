# ArbitrateNG | OpenLaw Africa

**v0.1.0 — initial working release.** A dependency-free, offline-capable browser tool for structured issue spotting under Nigeria's Arbitration and Mediation Act 2023 (AMA). Designed for law students, researchers and legal professionals. It records a human review; it is not an automated legal opinion or a substitute for legal counsel.

## Try it

Open `index.html` in a browser. Load the fictional example, change the answers, generate a review, and export it as Markdown or print it. No API key, AI model, account or server is needed. On GitHub Pages the same file can be hosted as a static website. The application does not transmit or persist user-entered information. External reference links open third-party sites. Use redacted or fictional inputs only.

## Features

- Ten transparent, source-linked research questions across form, consent, scope, drafting, jurisdiction and court referral.
- Four possible responses (including unknown, and not applicable where appropriate). No misleading validity score.
- Review report with outstanding issues, statutory pointers and optional reviewer notes.
- Local Markdown export and browser print.
- Six statutory reference summaries. See [source register](docs/SOURCES.md).
- Accessible labels, mobile responsive design, native controls and keyboard focus indicators.

## Run tests

Requires Node.js 22 or later for tests only. From the repository root:

```sh
node --test tests/core.test.cjs
```

The app runs directly in modern browsers without Node or installation. GitHub Actions runs the tests on pull requests and pushes.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md), [roadmap](docs/ROADMAP.md), and [review policy](docs/LEGAL_REVIEW.md). Contributions from law students, lawyers, developers, accessibility testers and translators are welcome. Useful contributions include verified authority corrections, test cases, accessibility improvements and well-documented feature work. Quality matters, not contribution counts.

## Status and limitations

Initial release, not independently lawyer-reviewed. No case-law database, automatic clause interpretation, amendment monitoring or legal outcome prediction. No current users, external contributors, downloads or adoption are claimed. The statutory references were checked against online reproductions on 22 December 2026; always check authoritative text, amendments and case law. No affiliation with Anthropic, CIArb, government or other institutions. Project name is a working name, not trademark-cleared.

MIT licence for original code and documentation; external linked materials retain their respective rights. See [LICENSE](LICENSE).
