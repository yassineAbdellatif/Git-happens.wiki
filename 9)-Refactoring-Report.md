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

# Refactoring Report

| Refactoring Type | What Changed | Why | Commit |
|---|---|---|---|
| **Replace Constant with Inline** | Used `supportedKinds` array instead of multiple !== checks | Cleaner and easier to maintain | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Move Function** | Moved nextClassCardStyle to component folder | Better code organization | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Add Logging** | Added error logs for calendar fetch failures | Better debugging and monitoring | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Replace Magic Number** | Show "Starting now" instead of "in 0 min" | Better UX | [25be65b74](https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0) |
| **Parameterize Configuration** | Removed hardcoded branch name from SonarCloud config | Works across all branches | [7f0bd804](https://github.com/yassineAbdellatif/Git-happens/commit/7f0bd804ee12868f199b60e0475761a4e2bc8bce) |
| **Extract Configuration** | Enabled SonarCloud & Codecov PR comments | Faster feedback in pull requests | [e2b9d486](https://github.com/yassineAbdellatif/Git-happens/commit/e2b9d486b41cfe9fff76ecdacea9c0805656b127) |
| **Fix Data Clumps** | Excluded untested UI files from coverage | Accurate coverage metrics | [828e6eb9](https://github.com/yassineAbdellatif/Git-happens/commit/828e6eb9e2bcb2a072ea22681f9479642abdc24b) |
| **Consolidate Configuration** | Updated CI/CD, jest, codecov, and sonar configs | Keep tools modern and working smoothly | [e6015bce](https://github.com/yassineAbdellatif/Git-happens/commit/e6015bce84134ce1ef1497a257042db12cceea83) |
