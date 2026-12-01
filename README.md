# API Automation Testing Framework

A REST API automation testing framework built with Playwright and TypeScript.

## Tech Stack

- Playwright
- TypeScript
- Node.js
- Zod (response schema validation)
- dotenv
- JSONPlaceholder REST API

## Project Structure

```text
api-automation-tests/
├── config/
│   └── env.ts
├── src/
│   ├── clients/
│   │   └── api-client.ts
│   ├── data/
│   │   └── user.data.ts
│   ├── fixtures/
│   │   └── api.fixture.ts
│   ├── schemas/
│   │   └── user.schema.ts
│   └── types/
│       └── user.types.ts
├── tests/
│   └── users/
│       ├── get-users.spec.ts
│       ├── post-users.spec.ts
│       ├── put-users.spec.ts
│       └── delete-users.spec.ts
├── .github/workflows/api-tests.yml
├── .env.example
├── .gitignore
├── LICENSE
├── package.json
├── playwright.config.ts
└── tsconfig.json
```

## How to run

Requirements: Node.js 22 (the version used in CI) and npm.

```bash
npm ci
cp .env.example .env
npm test
```

`.env` needs `API_BASE_URL` (the tests fail at start without it) and optionally
`API_TIMEOUT_MS` (default 30000). The example file points to the public
JSONPlaceholder API. No browser install is needed: these are API tests, and
the CI workflow does not install one.

Open the HTML report of the last run with:

```bash
npm run test:report
```

## Continuous integration

`.github/workflows/api-tests.yml` runs the tests on every push and pull request
to `main` and uploads the HTML report as an artifact.

## License

MIT, see [LICENSE](LICENSE).
