# Purpose
This page describes some items that should be kept in mind for contributors with write access - Collaborators.

# PR workflows
We have an OSS project with Continuous Deployment pipeline configured for it. With some deliberate thought or inadvertent changes, PR branch can be deployed to production without passing code review.

In order to prevent this issue, PR builds are not triggered automatically when non-Collaborator creates a PR.
At the same time branch policy is configured to prevent merge until Azure Pipeline job completes.

To keep PRs working and CI running for PRs next steps should be followed.

1. After PR is created high-level review is performed to check for changes into `azure-pipelines.yml` or `build/*` files.
2. if no changes present - add a PR comment with the following command `/AzurePipelines run`. See [documentation](https://docs.microsoft.com/en-us/azure/devops/pipelines/repos/github?view=azure-devops&tabs=yaml#comment-triggers)
3. if there are changes carefully review them and see if they remove some preconditions or checks and potentially lead to deployment. Otherwise, run a pipeline through a comment.