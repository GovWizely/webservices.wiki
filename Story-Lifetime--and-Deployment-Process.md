This page explains how a story should be managed, from it's inception to being deployed to production.

### Story Lifetime

The following points describe a story's lifetime, while also giving instructions on how to manage each step.

1. Creation: the story is created by someone. Often the person is Erik or Stuart from the ITA.

2. Start: to start the story, give it an estimate and click "Start".

3. Location of code: do your work on a [topic branch](http://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows#Topic-Branches).

4. When you feel your work is ready for review, open a PR against master then ask a dev capable of deploying to staging (James or Calum at time or writing) to deploy the work to staging. (See [Deploying to Staging](#deploying-to-staging) for more info.) Assign the PR to a developer for [code review](#Code-Review). Mark the story as "Finished".

5. When the work has been deployed to staging, mark the story as "Delivered". On the story, ask the requester to review the work, giving any details they'll need (URL, example search queries, etc.). Ask the requester to indicate on the story that they're happy with the work once they've reviewed it.

6. Once the requester is happy with the work, add the "requester review done" label to the PR.

7. At this point, if the PR hasn't been given the "code review done" label, badger the reviewer until they've reviewed the code. If both "done" labels have been given, the reviewer will merge the PR to master, causing it to be included in the next release to production.

8. Once the story has been deployed to production, the requester will mark the story as "Accepted". Lifetime over.

### Deploying to Staging


### Code Review