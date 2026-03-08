For each Sprint, list the commits containing refactoring information. The commit links should point
exactly to the lines where the refactoring took place, as shown in the Table below. You should also
provide a brief explanation about the reason(s) you performed each refactoring.
The complete list of refactoring types is available at
https://refactoring.com/catalog/ & https://refactoring.guru/refactoring/catalog
To keep track of your refactoring activity more effectively, you are advised to tag the commits including
refactoring with [Refactoring] prefix in the commit message. Also, make sure that the link opens directly
the file and the modified lines involved in the refactoring.

# Refactoring Report

| Refactoring Type | Description | Commit Link |
|---|---|---|
| **Replace Constant with Inline** | Refactor status check: use supportedKinds array instead of multiple !==  | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Move Function** | Move nextClassCardStyle to component-level styles folder (NextClassCard/styles/) | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Add Logging** | Add error logging for rejected calendar fetches in calendarService Promise.allSettled | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Replace Magic Number with Symbolic Constant** | UI: show "Starting now" when mins === 0 instead of "in 0 min" | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Fix Data Clumps** | Excluded untested UI files from SonarCloud coverage calculation | [828e6eb9](https://github.com/yassineAbdellatif/Git-happens/commit/828e6eb9e2bcb2a072ea22681f9479642abdc24b) |
| **Parameterize Configuration** | Remove hardcoded branch name from SonarCloud config | [7f0bd804](https://github.com/yassineAbdellatif/Git-happens/commit/7f0bd804ee12868f199b60e0475761a4e2bc8bce) |
| **Extract Configuration** | Enable SonarCloud and Codecov PR comments | [e2b9d486](https://github.com/yassineAbdellatif/Git-happens/commit/e2b9d486b41cfe9fff76ecdacea9c0805656b127) |
| **Consolidate Configuration** | CI upgrade: Update configuration files for CI/CD, codecov, jest, and sonar | [e6015bce](https://github.com/yassineAbdellatif/Git-happens/commit/e6015bce84134ce1ef1497a257042db12cceea83) |