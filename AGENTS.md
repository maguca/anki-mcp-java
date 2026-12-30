# Project instructions

- Java 17 minimum, Maven build, official MCP Java SDK.
- Keep MCP protocol wiring in `Main`, tool definitions and validation in `AnkiTools`, and AnkiConnect HTTP handling in `HttpAnkiGateway` behind `AnkiGateway`.
- Preserve stdio stdout exclusively for protocol messages; diagnostics go to stderr.
- Expose only named, documented Anki actions. Validate arguments and bound collection reads. Keep the HTTP endpoint on loopback.
- Add focused tests for transport, envelope, and validation behavior. Run `mvn verify` before committing.
- Maintain README, PROJECT_STATE, ARCHITECTURE, and DEPLOYMENT as behavior changes. Never record secrets or private card content.
- Before each commit verify effective Git author and committer are `maguca <11622773+maguca@users.noreply.github.com>` including environment overrides. Do not rewrite history.
## Shared memory

- GitHub is canonical for code, issues, pull requests, and CI. Google Drive `AI Shared Memory` is the shared-memory/decision index; do not duplicate code into Drive.
- Before substantial work, check Drive `AI Shared Memory` (`00_MASTER_INSTRUCTIONS.md`, `01_CARLO_PROFILE.md`, `02_ACTIVE_PROJECTS.md`, `05_GITHUB_INDEX.md`, and the relevant track folder) if available. Flag conflicts instead of silently choosing one.
- After substantial work, propose a concise shared-memory update: new facts, decisions, status changes, next steps, superseded information. Write shared-memory updates only with Carlo approval unless he explicitly told you to update shared memory.
- Keep credentials, tokens, customer data, pricing/legal/finance/security/infrastructure details out of Drive/shared memory unless Carlo explicitly approves scope.
