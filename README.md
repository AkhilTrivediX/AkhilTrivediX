# Hi, I'm Akhil Trivedi

Software engineer working on developer tools, browser automation, AI evaluation and distributed systems. I build software that handles real workflows and make it easier to understand when something goes wrong.

[Portfolio](https://akhilstack.com) · [LinkedIn](https://www.linkedin.com/in/AkhilTrivediX/)

## Open source contributions

- **Mastra**: Three merged fixes and a documentation contribution covering workflow reliability, event handling, authentication and deployment.
  - [#20233](https://github.com/mastra-ai/mastra/pull/20233): Fixed a race in concurrent SSO logins by tying PKCE verifiers to the matching OAuth state. Added regression tests.
  - [#20685](https://github.com/mastra-ai/mastra/pull/20685): Added a tested cache bypass for events explicitly marked local-only.
  - [#19639](https://github.com/mastra-ai/mastra/pull/19639): Handled failures during background workflow restart.
  - [#19579](https://github.com/mastra-ai/mastra/pull/19579): Documented build-time entry configuration for deployment and monorepos.
- [Apify Crawlee #3866](https://github.com/apify/crawlee/pull/3866): Fixed duplicate session and statistics writes during crawler shutdown. 70 tests and 8 CI checks passed. **Merged**.
- [assistant-ui #5020](https://github.com/assistant-ui/assistant-ui/pull/5020): Isolated hosted artifact previews with an iframe sandbox while keeping generated scripts functional. **Merged**.

## Selected work

| Project | What I built |
| --- | --- |
| [RunLens](https://github.com/AkhilTrivediX/runlens) | A TypeScript SDK, CLI and local dashboard for debugging Playwright and Puppeteer workflows. It captures retries, screenshots, DOM snapshots and failed requests in a SQLite trace. |
| [ToolTruth](https://github.com/AkhilTrivediX/ToolTruth) | An experiment in verifying MCP tool behaviour using sandbox tests and independent state observations. In [one refund case](https://github.com/AkhilTrivediX/ToolTruth#example-dev-001), a tested contract helped an agent reach the correct state where the original run failed. The repo includes the evaluation results and limitations. |
| [FieldMark](https://github.com/AkhilTrivediX/FieldMark) | A React and TypeScript document review tool with browser OCR, evidence linked to source fields, invoice validation and JSON/CSV export. |

## Engineering experience

Around six years of software engineering across full stack development, automation, distributed data processing and AI evaluation.

My main tools are TypeScript, JavaScript, Node.js, React, Next.js, Playwright and Puppeteer. I also work with APIs, databases, testing and cloud infrastructure.

I enjoy turning unclear problems into working systems and investigating the failures that only show up once those systems are running.
