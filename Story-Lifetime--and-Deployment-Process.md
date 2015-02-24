This page explains how a story should be managed, from it's inception to being deployed to production.

### Story Lifetime

The following points describe a story's lifetime, while also giving instructions on how to manage each step.

1. Creation: the story is created by someone. Often the person is Erik or Stuart from the ITA.

2. Start: to start the story, give it an estimate and click "Start".

3. Location of code: do your work on a [topic branch](http://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows#Topic-Branches).

4. When you feel your work is ready for review, open a PR against master then ask a dev capable of deploying to staging (James or Calum at time or writing) to deploy the work to staging. (See the "Deploying to staging" section below for more info on this.) Assign the PR to a developer.

5. Mark the story as "Finished".

6. When the work has been deployed to staging, mark the story as "Delivered", then mention on the story that the work can be reviewed on staging. Give whatever relevant details the story requester will need in order to review the work (URL, example search queries, etc.). Ask the requester to indicate on the story that they're happy with the work once they've reviewed it.

7. Once the requester is happy with the work


### Deploying to staging