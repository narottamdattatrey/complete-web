# Testing Backlog: Staff Monorepo

**Project:** Nest API + Next.js Web Monorepo (Turborepo)  
**Last Updated:** May 11, 2026  
**Status:** Ready for Phase 1 Kickoff

---

## Overview

This backlog implements automated testing across the full stack (API, Web, Integration) following the Microsoft Engineering Playbook principles. Tests will be gated at PR merge and run nightly for comprehensive coverage.

### Key Principles
- Code is incomplete without tests (Definition of Done)
- Fast feedback on every PR (unit + integration tests)
- Comprehensive validation on merge (all required gates must pass)
- Continuous quality signals (nightly e2e, perf, accessibility)

---

## Phase 1: Merge Gate Foundation (Weeks 1-2)
### Goal: Block regressions on every PR with fast feedback

---

### T1.1 – Set up Jest for API unit testing
**Type:** Setup  
**Effort:** 2 days  
**Priority:** Critical  

**Description:**
Configure Jest for the Nest API app with TypeScript support and base test infrastructure.

**Acceptance Criteria:**
- [ ] Jest installed and configured in `apps/api` with ts-jest preset
- [ ] `npm run test` from workspace root runs API tests
- [ ] `npm run test:watch` enables watch mode for development
- [ ] Test output reports coverage percentages per app
- [ ] GitHub Actions workflow can run tests in ~30s
- [ ] One sample unit test exists for AppService (demonstrates parameterized data)

**Definition of Done:**
- Configuration merged to main
- Test workflow green on sample test
- README updated with test running instructions

---

### T1.2 – Set up Jest for Web component testing
**Type:** Setup  
**Effort:** 2 days  
**Priority:** Critical  

**Description:**
Configure Jest for Next.js app with React Testing Library and component test infrastructure.

**Acceptance Criteria:**
- [ ] Jest configured for Next.js (next/jest preset)
- [ ] React Testing Library installed and wired
- [ ] `npm run test` from workspace root runs Web tests
- [ ] Component snapshot tests and behavior tests both work
- [ ] Test coverage reports generated alongside API tests
- [ ] One sample component test for a page (e.g., page.tsx renders properly)

**Definition of Done:**
- Configuration merged to main
- At least one passing component test
- Documented component testing patterns in README

---

### T1.3 – Configure Turbo test task orchestration
**Type:** Setup  
**Effort:** 1 day  
**Priority:** High  

**Description:**
Update turbo.json to define `test` task and cache strategy for both apps.

**Acceptance Criteria:**
- [ ] `turbo run test` runs API and Web tests in parallel
- [ ] Test task caches results (input hash from source + config)
- [ ] `turbo run test --no-cache` forces clean run
- [ ] Test task shows per-app output with prefixes (api:test, web:test)
- [ ] Task completes in <2 minutes for full monorepo

**Definition of Done:**
- turbo.json updated and validated
- Root package.json includes `test` script
- Confirmed parallel execution on local machine

---

### T1.4 – Add required GitHub Actions PR checks
**Type:** CI/CD  
**Effort:** 1.5 days  
**Priority:** Critical  

**Description:**
Create GitHub Actions workflow that runs all required checks on every PR and blocks merge if any fail.

**Acceptance Criteria:**
- [ ] Workflow triggers on PR open/update and on push to main
- [ ] Workflow runs in sequence: lint → type-check → test → coverage report
- [ ] Workflow reports results as GitHub Check Runs (success/failure badges)
- [ ] Workflow fails if any test fails (exit code != 0)
- [ ] Workflow fails if coverage drops below 70% (configurable per app)
- [ ] Branch protection rule requires this workflow to pass before merge
- [ ] Workflow completes in <5 minutes

**Definition of Done:**
- Workflow file in `.github/workflows/pr-checks.yml`
- Branch protection rule applied to main
- Test PR created and verified workflow runs successfully

---

### T1.5 – Write unit tests for API core service
**Type:** Feature  
**Effort:** 2 days  
**Priority:** High  

**Description:**
Implement unit tests for the AppService module, demonstrating mocking, parameterized tests, and edge cases.

**Acceptance Criteria:**
- [ ] AppService has >80% line coverage
- [ ] Tests cover normal flow, empty input, invalid input, error handling
- [ ] Mocks used for external dependencies (if any)
- [ ] Tests use Jest parameterized data (multiple inputs per test)
- [ ] Test output includes clear descriptions of what is being tested
- [ ] Tests run in <500ms

**Definition of Done:**
- Tests merged to main
- Coverage report shows >80% for AppService
- All tests pass locally and in CI

---

### T1.6 – Write unit tests for web page component
**Type:** Feature  
**Effort:** 2 days  
**Priority:** High  

**Description:**
Implement unit/component tests for main page, covering rendering, state, and user interactions.

**Acceptance Criteria:**
- [ ] page.tsx component test file created
- [ ] Test covers rendering with default props
- [ ] Test covers conditional rendering (if applicable)
- [ ] Test covers user interactions (clicks, input) if component is interactive
- [ ] Snapshot test exists (or documented why not used)
- [ ] Component test coverage >80%
- [ ] Tests run in <1 second

**Definition of Done:**
- Tests merged to main
- Coverage report shows >80% for page.tsx
- CI workflow passes

---

### T1.7 – Document test standards & writing guidelines
**Type:** Documentation  
**Effort:** 1 day  
**Priority:** Medium  

**Description:**
Create guides for writing tests in both API and Web apps, with examples and patterns.

**Acceptance Criteria:**
- [ ] Test naming conventions documented (e.g., `describe > it` structure)
- [ ] Example tests provided for API (unit, mocked, parameterized) and Web (component, interaction)
- [ ] Guidelines on mocking, test data, and test isolation
- [ ] Coverage expectations per app documented
- [ ] Document lives in root README or TESTING.md

**Definition of Done:**
- Document merged to main
- Linked from primary README
- Team reviews and acknowledges standards

---

## Phase 2: Integration & E2E Gates (Weeks 3-4)
### Goal: Validate API-web interactions and core user journeys

---

### T2.1 – Add Supertest for API integration testing
**Type:** Setup  
**Effort:** 1.5 days  
**Priority:** High  

**Description:**
Set up Supertest to test HTTP endpoints directly, without mocks.

**Acceptance Criteria:**
- [ ] Supertest installed and wired to Jest
- [ ] Sample integration test created for GET / endpoint
- [ ] Test validates HTTP response status and body
- [ ] Test can run against local dev server
- [ ] Turbo test task includes integration test output
- [ ] Integration tests complete in <2 seconds

**Definition of Done:**
- Integration test file created and passing
- Can run via `npm run test` from workspace root

---

### T2.2 – Write API integration tests for core endpoints
**Type:** Feature  
**Effort:** 2.5 days  
**Priority:** High  

**Description:**
Implement integration tests for AppController and any additional endpoints that exist or will exist.

**Acceptance Criteria:**
- [ ] Each public endpoint has at least one happy-path test
- [ ] At least one test covers error case (e.g., 404, 400)
- [ ] Tests validate request/response shape
- [ ] Tests do not depend on order (can run in any order)
- [ ] Baseline performance assertion included (e.g., response <200ms)
- [ ] Coverage report shows >85% for controller layer

**Definition of Done:**
- Tests merged to main
- All tests passing in CI
- Performance baseline documented in test comments

---

### T2.3 – Set up Playwright for E2E testing
**Type:** Setup  
**Effort:** 2 days  
**Priority:** High  

**Description:**
Install Playwright and configure for cross-browser testing of web app.

**Acceptance Criteria:**
- [ ] Playwright installed as dev dependency in web app
- [ ] Playwright config created with Chrome, Firefox, Safari targets
- [ ] Sample E2E test created (e.g., navigate to homepage)
- [ ] Test runs headless in CI and headed locally
- [ ] Screenshots/videos on failure enabled
- [ ] `npm run e2e` and `npm run e2e:ui` scripts work
- [ ] Turbo task defined for `e2e` (non-persistent, runs on demand)

**Definition of Done:**
- Playwright config in apps/web
- Sample test passing
- CI integration ready

---

### T2.4 – Write E2E test for critical user journey
**Type:** Feature  
**Effort:** 3 days  
**Priority:** Critical  

**Description:**
Implement 1-2 E2E tests covering core user workflows (e.g., visit homepage, make API call if applicable, verify rendering).

**Acceptance Criteria:**
- [ ] At least 1 E2E test written for primary user flow
- [ ] Test navigates across pages if applicable
- [ ] Test validates visible content (headings, text, buttons)
- [ ] Test includes accessibility checks (heading hierarchy, alt text where applicable)
- [ ] Test waits for network requests to complete (if API calls involved)
- [ ] Test runs on all configured browsers
- [ ] Test completes in <5 seconds per browser
- [ ] Flakiness: 0 failures in 10 consecutive local runs

**Definition of Done:**
- E2E test merged to main
- Passing locally and in CI on all browsers
- No flaky failures observed in trial runs

---

### T2.5 – Add Pact for consumer-driven contract testing (API)
**Type:** Setup  
**Effort:** 2 days  
**Priority:** Medium  

**Description:**
Set up Pact to validate API contract compatibility between web client and API backend.

**Acceptance Criteria:**
- [ ] Pact CLI installed
- [ ] Consumer test in web app mocks HTTP expectations
- [ ] Provider test in API verifies real endpoint matches consumer contract
- [ ] Contract file (JSON) generated and stored in version control
- [ ] Both tests run as part of normal test suite
- [ ] Workflow validates provider on API changes

**Definition of Done:**
- Consumer and provider tests created
- Contract file committed
- Tests passing in CI

---

### T2.6 – Configure test environment and mock data
**Type:** Setup  
**Effort:** 1.5 days  
**Priority:** Medium  

**Description:**
Create deterministic test fixtures and environment config for reproducible tests.

**Acceptance Criteria:**
- [ ] Test data factory/fixtures defined for common entities
- [ ] .env.test files created for both apps with test-specific config
- [ ] Hardcoded test IDs seeded consistently (not time-dependent)
- [ ] Mock Service Worker (MSW) set up for web app to intercept API calls
- [ ] Documented how to extend fixtures for new tests
- [ ] All tests use fixtures instead of hardcoded values

**Definition of Done:**
- Fixture files committed
- E2E and integration tests use fixtures
- Tests reproducible across runs

---

### T2.7 – GitHub Actions workflow for integration & E2E
**Type:** CI/CD  
**Effort:** 1.5 days  
**Priority:** High  

**Description:**
Extend PR workflow to include integration and E2E tests, with artifact upload.

**Acceptance Criteria:**
- [ ] Workflow runs Supertest integration tests
- [ ] Workflow runs Playwright E2E tests (all browsers)
- [ ] Screenshots and videos from E2E uploaded as artifacts on failure
- [ ] Test results reported as Check Runs on PR
- [ ] Workflow fails if any test fails
- [ ] Workflow completes in <10 minutes total
- [ ] Option to run nightly against production-like staging

**Definition of Done:**
- Workflow file updated in `.github/workflows/`
- Test PR created and verified workflow executes
- Artifacts available on failed run

---

## Phase 3: Quality & Performance Gates (Weeks 5-6)
### Goal: Prevent regressions in coverage, performance, and accessibility

---

### T3.1 – Add coverage thresholds & reporting
**Type:** Setup  
**Effort:** 1.5 days  
**Priority:** High  

**Description:**
Configure coverage reporting and enforce minimum thresholds per app.

**Acceptance Criteria:**
- [ ] Jest configured to generate coverage reports (LCOV + HTML)
- [ ] Coverage thresholds set: 70% lines (API), 65% lines (Web)
- [ ] CI workflow fails if coverage drops below threshold
- [ ] Coverage reports uploaded to PR as comment (via codecov or similar)
- [ ] HTML coverage reports viewable locally (`npm run test:coverage`)
- [ ] Coverage trend tracked (commit-by-commit)

**Definition of Done:**
- Jest coverage config in place
- Coverage reports generated on test runs
- Thresholds enforced in CI

---

### T3.2 – Integrate axe-core for accessibility testing
**Type:** Setup  
**Effort:** 1.5 days  
**Priority:** High  

**Description:**
Add automated accessibility checks to E2E tests using axe-core.

**Acceptance Criteria:**
- [ ] axe-core integrated with Playwright
- [ ] Accessibility checks run on all E2E tests
- [ ] Violations reported as test failures (Critical/Serious only)
- [ ] Warnings reported but don't block (logged)
- [ ] WCAG 2.1 Level A compliance checked
- [ ] Test output includes accessibility report

**Definition of Done:**
- axe-core checks embedded in E2E tests
- Sample violations caught and fixed
- Workflow includes accessibility results

---

### T3.3 – Set up k6 for performance baseline & load testing
**Type:** Setup  
**Effort:** 2.5 days  
**Priority:** Medium  

**Description:**
Install k6 and create performance tests for API endpoints.

**Acceptance Criteria:**
- [ ] k6 installed and configured
- [ ] Baseline script created for key API endpoints (GET /, any others)
- [ ] Script validates response time <200ms p50, <500ms p95
- [ ] Script validates success rate >99%
- [ ] Script runs with 1-10 concurrent users (ramp-up scenario)
- [ ] Results exported to JSON
- [ ] Threshold failures block merge (configurable)
- [ ] Local run: `npm run perf:baseline`

**Definition of Done:**
- k6 script in apps/api/test/perf/
- Baseline established and committed
- Thresholds set based on current performance

---

### T3.4 – Create nightly quality workflow
**Type:** CI/CD  
**Effort:** 1.5 days  
**Priority:** Medium  

**Description:**
Add GitHub Actions scheduled workflow for comprehensive nightly testing (e2e, perf, accessibility).

**Acceptance Criteria:**
- [ ] Workflow scheduled to run nightly (e.g., 2 AM UTC)
- [ ] Runs all E2E tests
- [ ] Runs k6 performance tests
- [ ] Runs accessibility checks across multiple pages
- [ ] Results emailed to team or posted to Slack (if configured)
- [ ] Failures create GitHub Issues with error details
- [ ] Workflow completes in <20 minutes

**Definition of Done:**
- Workflow file in `.github/workflows/nightly.yml`
- Scheduled successfully
- Test run executed and results verified

---

### T3.5 – Write integration tests for API<->Web contract
**Type:** Feature  
**Effort:** 2 days  
**Priority:** High  

**Description:**
Create Pact tests to validate API contract changes don't break web client expectations.

**Acceptance Criteria:**
- [ ] Web app has consumer tests for all API endpoints it calls
- [ ] API provider tests verify real endpoints match contract
- [ ] Contract tests block merge if provider validation fails
- [ ] Documentation on adding new contract tests
- [ ] Example: if web fetches from GET /, test validates response shape

**Definition of Done:**
- Consumer tests in web app
- Provider tests in API app
- Contract file versioned
- CI validates contracts

---

### T3.6 – Add mutation testing (optional but recommended)
**Type:** Exploration  
**Effort:** 2 days  
**Priority:** Low  

**Description:**
Introduce mutation testing to validate test quality (stryker or pitest).

**Acceptance Criteria:**
- [ ] Mutation testing tool installed (e.g., Stryker)
- [ ] Baseline mutation score established (target >70%)
- [ ] Runs on-demand or nightly, not blocking
- [ ] Report shows which tests are weak (low kill rate)
- [ ] Documentation on interpreting results

**Definition of Done:**
- Tool configured and one test run completed
- Baseline recorded
- Recommendations for improving test quality documented

---

### T3.7 – Document test strategy & SLOs
**Type:** Documentation  
**Effort:** 1 day  
**Priority:** Medium  

**Description:**
Publish testing strategy doc covering pyramid, tools, coverage goals, and execution.

**Acceptance Criteria:**
- [ ] Document includes test pyramid diagram (unit/integration/e2e ratios)
- [ ] Tool choices explained with justification
- [ ] Coverage targets per app documented (70/65)
- [ ] Performance baselines documented (response times, throughput)
- [ ] Flaky test handling process documented
- [ ] PR review guidance for test changes
- [ ] Document lives in TESTING.md or ADR

**Definition of Done:**
- Document merged to main
- Team reviews and acknowledges
- Linked from primary README

---

## Phase 4: Observability & Maintenance (Weeks 7+)
### Goal: Sustain test quality and establish feedback loops

---

### T4.1 – Add test execution time tracking
**Type:** Setup  
**Effort:** 1 day  
**Priority:** Medium  

**Description:**
Capture and report test execution times to identify slow tests and regressions.

**Acceptance Criteria:**
- [ ] Jest reports execution time per test
- [ ] Turbo reports time per app's test task
- [ ] Slow tests flagged if >1s (unit) or >5s (e2e)
- [ ] Trend tracked commit-by-commit
- [ ] Alert if test suite total time increases >20%

**Definition of Done:**
- Timing data captured and reported
- Baseline established
- Alerts configured

---

### T4.2 – Flaky test quarantine process
**Type:** Process  
**Effort:** 0.5 day  
**Priority:** High  

**Description:**
Define process for detecting, quarantining, and fixing flaky tests.

**Acceptance Criteria:**
- [ ] CI workflow tracks test failure rate per test
- [ ] Flaky tests (>5% failure rate) quarantined with `@skip` + issue link
- [ ] GitHub Issue created with "test-flakiness" label
- [ ] SLA: investigate within 2 days, fix within 1 week
- [ ] Root causes documented (timing, network, clock-dependent)

**Definition of Done:**
- Process documented in TESTING.md
- Flakiness tracking method chosen
- Example: if E2E test fails >1 in 10 runs, it's flagged

---

### T4.3 – Coverage trend dashboard
**Type:** Setup  
**Effort:** 1.5 days  
**Priority:** Medium  

**Description:**
Set up coverage reporting service to track trends over time.

**Acceptance Criteria:**
- [ ] Coverage data persisted (Codecov, SonarQube, or custom)
- [ ] PR comments show coverage delta vs main
- [ ] Dashboard shows coverage trend per app
- [ ] Alerts if coverage drops >5 percentage points
- [ ] Historical comparison (week-over-week, month-over-month)

**Definition of Done:**
- Service configured and integrated with CI
- First coverage report uploaded
- Dashboard accessible to team

---

### T4.4 – Test debt backlog & quarterly review
**Type:** Process  
**Effort:** 0.5 day  
**Priority:** Medium  

**Description:**
Establish process for tracking test debt and reviewing quarterly.

**Acceptance Criteria:**
- [ ] "test-debt" label used for issues (missing test coverage, low quality)
- [ ] Backlog grooming session quarterly
- [ ] Metrics reviewed: coverage trend, flakiness, execution time
- [ ] Priorities adjusted based on value vs cost
- [ ] Report published (can be internal)

**Definition of Done:**
- Process documented
- First quarterly review scheduled
- Backlog items labeled and prioritized

---

### T4.5 – Test documentation & onboarding guide
**Type:** Documentation  
**Effort:** 1 day  
**Priority:** Medium  

**Description:**
Create onboarding guide for new team members on running and writing tests.

**Acceptance Criteria:**
- [ ] Quick-start: how to run all tests locally
- [ ] How to run specific app tests
- [ ] How to write a unit test (API + Web examples)
- [ ] How to debug a failing test locally
- [ ] Troubleshooting common issues
- [ ] Links to tool docs (Jest, Playwright, k6)

**Definition of Done:**
- Guide published in TESTING_GETTING_STARTED.md
- Reviewed by new team member or peer
- Linked from main README

---

### T4.6 – CI/CD performance optimization
**Type:** Engineering  
**Effort:** 1 day  
**Priority:** Low  

**Description:**
Optimize CI workflows for speed (caching, parallelization, artifact reuse).

**Acceptance Criteria:**
- [ ] Turbo cache enabled in CI (shared cache backend optional)
- [ ] Test tasks parallelized across jobs if beneficial
- [ ] Dependencies cached (node_modules, npm cache)
- [ ] Artifacts reused across jobs (build outputs, reports)
- [ ] Workflow completes in <5 minutes for PR checks

**Definition of Done:**
- Workflow timings reduced
- Cache hits verified in logs
- Documented cache strategy

---

## Backlog Summary

| Phase | Weeks | # Tickets | Focus | Est. Effort |
|-------|-------|-----------|-------|-------------|
| **1: Foundation** | 1-2 | 7 | Unit tests, PR gates, CI setup | 12 days |
| **2: Integration** | 3-4 | 7 | E2E, contract, API integration | 16 days |
| **3: Quality** | 5-6 | 7 | Coverage, perf, accessibility, mutation | 12.5 days |
| **4: Maintenance** | 7+ | 6 | Observability, process, docs | 4 days |
| **TOTAL** | - | 27 | All areas | ~44.5 days |

---

## Implementation Notes

### Assumptions
- Team of 1-2 engineers working full-time on this project
- Both API and Web have greenfield test coverage (minimal tests now)
- GitHub Actions available (public repo)
- No external paid services required initially (but codecov/sonarqube recommended later)

### Sequencing
**Start Phase 1 immediately** – establishes PR protection and prevents regression.  
**Phase 2 mid-project** – once core API and Web features are stable.  
**Phase 3+ as project matures** – deeper quality signals.

### Effort Scaling
- If team has 1 engineer: ~2-3 weeks for Phase 1, then 1 phase per sprint
- If team has 2+ engineers: phases can run in parallel (one engineer per phase)
- Adjust ticket scope if team capacity changes

### Success Criteria
- ✅ Every PR is validated by tests before merge
- ✅ Coverage trends upward or stays flat (never drops)
- ✅ Flaky tests fixed within SLA
- ✅ E2E tests catch real regressions (manual testing effort reduced)
- ✅ Performance improvements tracked and celebrated
- ✅ Team confidence in refactoring without manual regression testing

---

## Questions to Discuss Before Kickoff

1. **Coverage targets:** Are 70% (API) and 65% (Web) acceptable? Adjust if needed.
2. **E2E scope:** Are there specific user journeys that must be tested? List them.
3. **Performance baselines:** What are your current response times? Use as baselines.
4. **CI/CD provider:** Confirmed GitHub Actions? Any cost constraints?
5. **Reporting:** Prefer email/Slack/GitHub Issues for test results?
6. **Accessibility:** WCAG 2.1 Level A or AA compliance needed?
7. **Load testing environment:** Should k6 tests run against staging or CI-spun environment?

---

## References

- [Microsoft Engineering Playbook – Testing](https://microsoft.github.io/code-with-engineering-playbook/automated-testing/)
- [Jest Documentation](https://jestjs.io/)
- [Playwright Documentation](https://playwright.dev/)
- [Supertest Documentation](https://github.com/visionmedia/supertest)
- [Pact Documentation](https://docs.pact.foundation/)
- [k6 Documentation](https://k6.io/docs/)
- [axe-core Documentation](https://github.com/dequelabs/axe-core)

---

**Last Review:** May 11, 2026  
**Next Review:** After Phase 1 completion or first sprint retrospective
