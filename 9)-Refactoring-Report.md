For each Sprint, list the commits containing refactoring information. The commit links should point
exactly to the lines where the refactoring took place, as shown in the Table below. You should also
provide a brief explanation about the reason(s) you performed each refactoring.
The complete list of refactoring types is available at
https://refactoring.com/catalog/ & https://refactoring.guru/refactoring/catalog
To keep track of your refactoring activity more effectively, you are advised to tag the commits including
refactoring with [Refactoring] prefix in the commit message. Also, make sure that the link opens directly
the file and the modified lines involved in the refactoring.

# Refactoring Report

# Refactoring Report

| Refactoring Type | Description | Reason | Commit Link |
|---|---|---|---|
| **Replace Constant with Inline** | Refactor status check: use supportedKinds array instead of multiple !== | Reduces code duplication and improves readability. Using an array with `.includes()` is more maintainable than chaining multiple inequality checks, making it easier to add/remove supported kinds in the future. | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Move Function** | Move nextClassCardStyle to component-level styles folder (NextClassCard/styles/) | Improves code organization by co-locating styles with their components. This follows the single responsibility principle and makes the codebase more modular and easier to maintain. | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Add Logging** | Add error logging for rejected calendar fetches in calendarService Promise.allSettled | Enhances debugging and monitoring capabilities. Error logs help identify issues with calendar integrations in production, enabling faster issue resolution and better observability. | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Replace Magic Number with Symbolic Constant** | UI: show "Starting now" when mins === 0 instead of "in 0 min" | Improves user experience clarity. "Starting now" is more intuitive and user-friendly than "in 0 min", making the application more accessible and reducing confusion. | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Parameterize Configuration** | Remove hardcoded branch name from SonarCloud config | Makes the configuration environment-agnostic and reusable across different branches and deployment environments. Eliminates the need for manual configuration updates when working with different branches. | [7f0bd804](https://github.com/yassineAbdellatif/Git-happens/commit/7f0bd804ee12868f199b60e0475761a4e2bc8bce) |
| **Extract Configuration** | Enable SonarCloud and Codecov PR comments | Improves code review feedback by providing automated quality metrics directly in pull requests. This enables developers to catch issues earlier in the development cycle without manually checking external dashboards. | [e2b9d486](https://github.com/yassineAbdellatif/Git-happens/commit/e2b9d486b41cfe9fff76ecdacea9c0805656b127) |
| **Fix Data Clumps** | Exclude untested UI files from SonarCloud coverage calculation | Ensures accurate coverage metrics by preventing untested components from skewing overall coverage percentages. This gives a more realistic view of code quality and highlights areas that actually need testing. | [828e6eb9](https://github.com/yassineAbdellatif/Git-happens/commit/828e6eb9e2bcb2a072ea22681f9479642abdc24b) |
| **Consolidate Configuration** | CI upgrade: Update configuration files for CI/CD, codecov, jest, and sonar | Modernizes the development toolkit and ensures compatibility with current industry standards. Consolidating configuration updates improves build reliability, test execution speed, and code quality analysis across the entire project. | [e6015bce](https://github.com/yassineAbdellatif/Git-happens/commit/e6015bce84134ce1ef1497a257042db12cceea83) |