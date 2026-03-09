At the end of each Sprint record the values for each of the following metrics:
size, duplication, documentation, complexity, technical debt, security vulnerabilities, and code
convention violations.
You should take actions in each Sprint to improve these metrics. List the commits and pull requests in
which technical debt, security vulnerabilities, and code convention violations have been addressed. Link
to your Refactoring report actions taken to improve complexity, duplication, readability and other
design/code quality metrics.
Finally, create a chart showing the evolution of each metric over the Sprints.

# Sprint 1
No features implemented in Sprint 1

# Sprint 2
In Sprint 2, we integrated static analysis tools (SonarQube) and coverage reporting (Codecov). Our primary focus was establishing a clean baseline, resulting in 0% code duplication and an 'A' rating in Security and Reliability. While overall coverage is 22.4%, our core logic branches are covered at 79.24%, showing a targeted testing strategy.

## Commits for maintenance
### Security
https://github.com/yassineAbdellatif/Git-happens/commit/eb11f4d64ce74e4d02f8025a8651b11db5cf0e16


## Metrics
<img width="950" height="450" alt="image" src="https://github.com/user-attachments/assets/a9452085-fcaa-46ce-ac00-1db9ab86610c" />
<img width="950" height="450" alt="image" src="https://github.com/user-attachments/assets/9cdd802a-4b22-4085-8bdd-d90775fe2b44" />




## Release 2 (Sprint 3 & Sprint 4)

Coverage & CI Configuration — Summary of Work Done
1. CI Pipeline Expansion (ci.yml)
The GitHub Actions CI workflow was significantly enhanced to support broader branch coverage and deeper quality checks:

Branch triggers expanded: The CI pipeline was updated to trigger on main, sprint_one, release_two, and sprint_two for pushes, and on all branches ('**') for pull requests. This ensures that every pull request, regardless of its target branch, goes through the full quality pipeline.
Permissions configured for PR decoration: The quality job was given explicit pull-requests: write and checks: write permissions, enabling both SonarCloud and Codecov to post inline comments and check results directly on pull requests.
Integration test step added: A dedicated Run integration tests with coverage step was added to the CI pipeline, running npm run test:integration:coverage separately from unit tests. This ensures integration test coverage is captured independently.
Dual Codecov uploads: The pipeline now uploads two separate coverage reports to Codecov — one for unit tests (flagged as unittests) and one for integration tests (flagged as integration). The unit test upload is set to fail_ci_if_error: true, enforcing that coverage reporting must succeed for the build to pass.
SonarCloud Quality Gate enforcement: The continue-on-error flag was removed from the SonarCloud Quality Gate check, meaning the build will now fail if the quality gate standards are not met. Previously, failures were silently ignored.
SonarCloud PR decoration enabled: Added -Dsonar.pullrequest.github.summary_comment=true, -Dsonar.pullrequest.provider=github, and -Dsonar.pullrequest.github.repository=yassineAbdellatif/Git-happens to the SonarScanner arguments, enabling SonarCloud to post summary comments directly on GitHub PRs.
2. Codecov Configuration (codecov.yml)
The Codecov configuration was overhauled to provide better coverage visibility and enforce standards:

Coverage targets set: Project-level coverage target was set to auto (tracks against base), and patch-level coverage target was set to 80%, meaning all new code introduced in PRs must have at least 80% test coverage.
Patch coverage enforcement: informational: false was set on the patch status, meaning Codecov will block PRs that fail to meet the 80% new-code coverage threshold.
Comment layout improved: The PR comment layout was updated to "reach,diff,flags,components,files,footer", providing a richer breakdown of coverage data including per-component and per-file coverage diffs.
Component management introduced: Frontend and backend were configured as separate Codecov components (app/frontend/** and app/backend/**), enabling per-component coverage tracking and visibility in PR comments.
Expanded ignore list: Added **/dist/**, **/build/**, **/coverage/**, and **/__mocks__/** to the ignore list, ensuring generated/build artifacts and test mocks don't inflate or deflate coverage metrics.
3. SonarCloud Configuration (sonar-project.properties)
Multiple iterations were made to fine-tune SonarCloud's coverage analysis:

Integration test coverage paths added: sonar.javascript.lcov.reportPaths and sonar.typescript.lcov.reportPaths were updated to include both lcov.info and coverage/integration/lcov.info, so SonarCloud aggregates coverage from both unit and integration tests.
Hardcoded branch removed: The sonar.branch.name=main hardcoded line was removed, allowing SonarCloud to automatically detect the branch from the CI environment. This was necessary for proper PR analysis.
Coverage exclusions refined: The sonar.coverage.exclusions was progressively tuned across several commits. Initially, the entire frontend (app/frontend/**) was excluded, but this was reverted to allow frontend coverage to be tracked. The final configuration excludes only files that genuinely have no tests:
Test files (**/*.test.ts, **/*.test.tsx, **/tests/**)
UI layer files: **/screens/**, **/components/**, **/styles/**, **/navigation/**, **/context/**, **/types/**
Specific hooks: useMapLogic.ts, useCalendarLogic.ts, useNextClass.ts
Auth module (**/auth/**)
Entry points: App.tsx, index.ts (frontend & backend)
Calendar services: calendarListService.ts, calendarService.ts
PR decoration configured: Added sonar.pullrequest.provider=github and sonar.pullrequest.github.repository to enable GitHub PR integration.
Mock exclusion added: **/__mocks__/** was added to sonar.exclusions to prevent mock files from being analyzed as production code.
4. Jest Configuration (jest.config.backend.js & jest.config.integration.js)
Both Jest configurations were updated with explicit collectCoverageFrom patterns:

Coverage now explicitly collects from app/**/*.{ts,tsx,js,jsx}, ensuring all source files are included in the coverage report.
Excluded from collection: test files, node_modules, dist, build, coverage, and __mocks__ directories.
This was applied to both the backend unit test config and the integration test config, ensuring consistent coverage collection across all test suites.

<img width="1845" height="858" alt="image" src="https://github.com/user-attachments/assets/e3ed0784-9073-4500-beba-11712b6a2b10" />
<img width="1637" height="893" alt="image" src="https://github.com/user-attachments/assets/b981d987-7b26-4331-a6f1-db1c370f0bc0" />

