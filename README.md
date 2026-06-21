# GitHub Actions Task

Simple GitHub Actions workflow that runs on pull requests.

The workflow [`github-actions.yml`](.github/workflows/github-actions.yml):

- has a run name that includes the user who triggered it (`github.actor`);
- is triggered on pull request creation;
- defines a workflow-level environment variable `GITHUB_ACTIONS`;
- contains a single job `github-task-job` running on `ubuntu-latest`;
- prints the `GITHUB_ACTIONS` variable, the branch and repository, and the triggering event.
