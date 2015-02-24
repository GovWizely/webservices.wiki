This page explains how a story should be managed, from it's inception to being deployed to production.

### Story Lifetime

The following points describe a story's lifetime, while also giving instructions on how to manage each step.

1. Creation: the story is created by someone. Often the person is Erik or Stuart from the ITA.

2. Start: to start the story, give it an estimate and click "Start".

3. Location of code: do your work on a [topic branch](http://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows#Topic-Branches).

4. When you feel your work is ready for review, open a PR against master then ask a dev capable of deploying to staging (James or Calum at time or writing) to deploy the work to staging. (See the "Deploying to staging" section below for more info on this.) Assign the PR to a developer for code review.

5. Mark the story as "Finished".

6. When the work has been deployed to staging, mark the story as "Delivered". On the story, ask the requester to review the work, giving the details they'll need in order to review the work (URL, example search queries, etc.). Ask the requester to indicate on the story that they're happy with the work once they've reviewed it.

7. Once the requester is happy with the work, add the "requester review done" label to the PR.

8. At this point, if the PR hasn't been given the "code review done" label, badger the reviewer until they've reviewed the code. If both "done" labels have been given, the reviewer will merge the PR to master, causing it to be included in the next release to production.

9. Once the story has been deployed to production, the requester will mark the story as "Accepted". Lifetime over.


### Deploying to Staging


### Code Review