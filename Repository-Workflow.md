### Git Workflow

Why? A well defined workflow allows our team to write code confidently and safely. With extra branches there are dedicated environments to ensure that code is both well tested, and simple to recover. 

[Here is a diagram.](https://drive.google.com/file/d/1v2-SwNzxT1AxCV6T3DyKCa3KujmsJsu8/view?usp=sharing)

### Branches Briefly Explained

1. master - represents the safest version of the current code base. All changes that are merged to master have been tested several times and work in all current code environments.
2. develop - at most times is as safe to run as master. Current sprint tasks are written off the develop branch. When a sprint is completed, all changes are merged back into develop and thoroughly tested.
3. release/X.x - is the current production environment code. At the end of a sprint, the current develop code is branched off into a new release.
4. integration/X.x - is the most volatile acting branch. The purpose of this branch is to test all current sprint tasks together before merging into develop. Features **must** be tested here before being merged back into develop. At the end of a sprint, a new integration version is made by branching from develop.
5. feature/... - is a branch that holds an isolated sprint task. Code changes should be tested in this environment before moving on to an integration test.
6. hotfix/... - is a branch that holds a smaller high priority fix that must reach release as soon as possible (e.g a text change or low-LOC/low-dependency fix). Before starting a hotfix branch, the task should be approved as a suitable hotfix rather than feature.

### Diagram Information

Green lines are code merges that require no PR approval.

Red lines require an approved PR.  

Blue lines (singular) should only be done once per sprint to migrate develop code into a new release branch.

The code transactions (numbers) on the diagram are as follows: 
1. branching off develop into a feature branch
2. merging feature code into integration for secondary testing after passing CI tests and a round of personal testing
3. following approval for a hotfix change, branching release code into a hotfix branch
4. following an approved PR, hotfix code is merged back into release
5. merge down commits to sync hotfix changes across the rest of the branches
6. same as 5
7. same as 5
8. following an extensive test of all new sprint features, develop is merged off into the next release 

### Basic Branch/PR Etiquette

1. Please title merge down (see 5, 6, 7 in diagram) branches as "**Merge Down**". This notifies the reviewer that the PR can be passed quickly and requires a less extensive check.
2. Make sure your PR also includes new unit tests to cover any new code you're adding.
3. All hotfix branches should be prefixed "hotfix/", and all feature branches should be prefixed "feature/". This allows other team members to quickly identify what the branch is for (sometimes even a semi-detailed branch name is hard to understand).
4. When a branch is no longer required (hotfix merged to release, feature merged back into develop), please delete it from the repository. Note that keeping the copy on your local machine is still recommended.
5. Merging to integration doesn't require a PR approval but please complete your merge via a pull request. This ensures that code changes pass CI testing which is required.
6. To reviewers: at all possible times, please either approve PRs or submit feedback. Before you approve any PR, pull the branch to your local machine and try running it. This is necessary because we don't have a formal QA person. If the PR is out of your field of knowledge notify somebody else in the case comments.

### Abbreviations

* CI - Continuous Integration (Travis CI)
* LOC - Lines of Code
* PR - Pull Request