This page explains how a story should be managed, from its inception to being deployed to production.

### Story Lifetime

The following points describe a story's lifetime, while also giving instructions on how to manage each step.

1. Creation: the story is created by someone. Often the person is Erik or Stuart from the ITA.

2. Start: to start the story, give it an estimate and click "Start".

3. Location of code: do your work on a [topic branch](http://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows#Topic-Branches).

4. When you feel your work is ready for review, open a PR against master then ask a dev capable of deploying to staging (James or Calum at time or writing) to deploy the work to staging. (See [Deploying to Staging](#deploying-to-staging) for more info.) Assign the PR to a developer for [code review](#Code-Review). Mark the story as "Finished". Please squash your commits into one at this point.

5. When the work has been deployed to staging, mark the story as "Delivered". On the story, ask the requester to review the work, giving any details they'll need (URL, example search queries, etc.). Ask the requester to indicate on the story that they're happy with the work once they've reviewed it.

6. Once the requester is happy with the work, add the "requester review done" label to the PR. While this has been going on, you may find that the code reviewer has given the PR the "needs code changes" label and has marked the story "Started". If so, act on their feedback, making the necessary changes.

7. At this point, if the PR hasn't been given the "code review done" label, badger the reviewer until they've reviewed the code. If both "done" labels have been given, the reviewer will merge the PR to master, causing it to be included in the next release to production.

8. Once the story has been deployed to production, the requester will mark the story as "Accepted". Lifetime over.

### Deploying to Staging

As much as possible, we'll use the "staging" branch to deploy to staging.

The trick to managing staging is to be aware of everything that needs to be there when you need to deploy something. e.g., if you need to deploy someone's work, but there are other changes already on staging that haven't been reviewed yet, you need to set the staging branch up so that it contains both changes. There are several ways you can do this. Starting from scratch, I'd do:
```
git fetch
git checkout staging
git reset --hard origin/master
git cherry-pick [sha of work that's already there]
git cherry-pick [sha of work I'm deploying]
git push -f origin staging
```
YMMV. A merge-based approach may work just as well. You may find that all you need to do is merge/cherry-pick onto staging (i.e. there may be no need to `reset` to master). As long as you get everything that needs to be on the staging branch in place, exact instructions aren't that useful here.

Once the staging branch contains everything necessary and passes specs, deploy. If possible, mark all "Finished" stories as "Delivered" afterwards. 

### Code Review

When reviewing code, in addition to making sure the changes fulfil the request of the story, please check:
- That specs pass.
- Test coverage: should always be kept at 100%.
- Code Climate score: it should never decrease, unless there's a good reason.
- That the source has been formatted by `rubocop -a`.

After reviewing the code, please give the PR either a "code review done" or "needs code changes" label. If the PR needs changes, mark the story as "Started" in PT.

### Production Deployment Process

Our policy is: if it's on master, it's good to go to production.

We'll deploy to production once per week. After doing so, the release engineer (James at time or writing) will tag the Git repo indicating which commit was deployed. Tag format will be something like "RELEASE_20141225134500".