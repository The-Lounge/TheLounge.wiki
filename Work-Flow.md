Work on The Lounge is divided into units intended to take .5 - 8 hours to complete. Work units are categorized as either **features** or **defects**. Features are new behaviors to be added to the platform. Defects are observed deviations in developed behavior from the original spec for a feature. Work units are currently documented and tracked as GitHub issues. The description of each feature issue (as marked with a **Feature** tag), serves an exact description of how that behavior is implemented in the app. The goal is to have every aspect of how the app behaves traceable to specific documented requirement.

Best practice is to work on one issue at a time. Each feature/defect should be developed on its own branch (a **feature branch**), named as `f##-shortDescription` (ex. `f50-homeView`) for features or `d##-shortDesc` (ex. `d63-loginRedirect`) for defects. If work on an issue is blocked, it should be marked with the **BLOCKED** label. Multiple issues should not be developed on the same branch, and only behavior included in the description should be developed for each issue.

Until versioning is handled through the build, commits should be pushed through the use of the [`npm version --patch`](https://docs.npmjs.com/cli/version) command. This command runs ESLint and unit tests, bumps the semantic version number, and finally pushes local commits.

When development of an issue is completed, the branch should be pull requested to `master`. When the following criteria are met, the branch will be merged:
- **No Merge Conflicts** - prerequisite to merge...
- **Passing Circle CI Build** - must be deployable
- **Behavior is verified to match issue description**