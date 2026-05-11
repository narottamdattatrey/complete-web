# Staff Management Platform (Complete Web)

Full-stack monorepo with Nest.js API backend and Next.js web frontend, orchestrated with Turborepo.

## Quick Start

### Prerequisites
- Node.js 18+
- npm 9+

### Development

```bash
# Install dependencies (workspace-level)
npm install

# Start both API and Web in development mode
npm run dev

# API runs on http://localhost:3000
# Web runs on http://localhost:3001
```

### Running Tests

```bash
# Run all tests (API + Web)
npm run test

# Run tests in watch mode
npm run test:watch

# Run tests for a specific app
npm run test --filter=api
npm run test --filter=web

# View coverage report
npm run test:coverage
```

### Building

```bash
# Build all apps
npm run build

# Build specific app
npm run build --filter=api
npm run build --filter=web
```

## Project Structure

```
staff/
├── apps/
│   ├── api/              # Nest.js backend (port 3000)
│   │   ├── src/
│   │   ├── test/
│   │   └── package.json
│   └── web/              # Next.js frontend (port 3001)
│       ├── app/
│       ├── public/
│       └── package.json
├── node_modules/         # Hoisted workspace dependencies
├── package.json          # Root workspace config
├── turbo.json            # Turborepo pipeline
└── README.md
```

## Testing Strategy

See [TESTING_BACKLOG.md](./TESTING_BACKLOG.md) for comprehensive testing roadmap.

### Immediate (Phase 1)
- Unit tests for API and Web (Jest + React Testing Library)
- GitHub Actions PR checks (lint, type-check, test)
- Coverage thresholds enforced

### Short-term (Phase 2)
- API integration tests (Supertest)
- End-to-end tests (Playwright)
- API contract testing (Pact)

### Medium-term (Phase 3)
- Performance baselines (k6)
- Accessibility automation (axe-core)
- Nightly comprehensive testing

## Contributing

1. Create feature branch from `main`
2. Make changes and add tests
3. Run `npm run test` and `npm run lint` locally
4. Create PR – GitHub Actions will validate
5. Merge after all checks pass

See [TESTING_BACKLOG.md](./TESTING_BACKLOG.md#phase-1-merge-gate-foundation-weeks-1-2) for test writing guidelines.

## Available Scripts

### Root Workspace
- `npm run dev` – Start all apps in development mode
- `npm run build` – Build all apps
- `npm run lint` – Lint all apps
- `npm run test` – Test all apps
- `npm run test:watch` – Test in watch mode
- `npm run test:coverage` – Generate coverage reports

### Per-App (api, web)
- `npm run --workspace=api <script>`
- `npm run --workspace=web <script>`

## Technology Stack

### Backend (Nest.js)
- Framework: NestJS 11
- Language: TypeScript
- Runtime: Node.js

### Frontend (Next.js)
- Framework: Next.js 16
- UI Framework: React 19
- Styling: Tailwind CSS
- Language: TypeScript

### Monorepo & DevOps
- Monorepo: npm workspaces + Turborepo
- CI/CD: GitHub Actions
- Testing: Jest, Supertest, Playwright, Pact, k6

## License

UNLICENSED
