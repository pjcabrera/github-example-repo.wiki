This document describes the day to day workflow we will have on GitHub. But first let’s discuss the repository branch structure.

# Repository branch structure

### The repository will have 2 major branches:

**master**

This branch tracks the released code. Release tags are created off of it. No development commits should be made against master branch. Only merges from the develop branch are allowed. _Exception: hotfix branches for fatal production bugs on a live system._

**develop**

This is where ongoing development sprint branches live. Sprint branches are created from this branch. No development commits should be made against develop branch. Only merges from individual sprint branches are allowed.

Master will have several hotfix branches, as needed:

**hotfix-short-hotfix-name**

This is where hotfix development happens. Pull requests should be issued against the master branch. Once merged to master, the hotfix branch should be merged to develop and to the current sprint branch.

### Branch **develop** will have a number of sprint branches.

**sprint-20150901**

Sprint branches will start with the name “sprint” and the date of the start of the sprint in YYYYMMDD format. Sprint branches will be created on the upstream repo as part of sprint planning, before work on the sprint is to begin.

### Each sprint branch will have one or more feature and work-in-progress branches.

* **wip-featurenumber-short-feature-name** for work-in-progress 
* **feature-featurenumber-short-feature-name** for the final squashed commit & pull request branch

The wip branch is where feature development happens. Pull requests should be issued from the final feature branch against the parent sprint branch.

_For the feature number, append the name of the feature tracking system to the feature number. For example, wip-jira100-short-feature-name for issue #100 tracked on JIRA, or wip-pt100-short-feature-name for a feature tracked on Pivotal Tracker, or wip-gh100-short-feature-name for a feature tracked as a GitHub issue._

_If your feature doesn't have a number (because it was sent in an email or other conversation), you could skip the number and just have the short feature name. But it would be best to track the feature request in a feature request system by copying the email there or writing there a summary of the conversation that started the feature request, then use that feature number for the feature branch._

# Quick Dos and Don’ts
Here’s the short version of what you need to know. Once you fork and clone the original repository code:

* **Never, ever, do anything in master branch.** The branch develop is the head of development, master is for stable releases! Create hotfix branches for hotfixes.
* **Don’t develop on the develop branch.** Always create feature branch specific to the issue you’re working on. Create this feature branch on the sprint branch to which the feature is assigned.
* **A single feature branch should represent changes related to a single issue.** If you decide to work on another issue, create another feature branch from the sprint branch.
* **Do not merge the upstream sprint branch with your feature branch**; rebase your branch on top of the upstream sprint branch. See the example commands in the day to day workflow section.

# First steps for creating a working copy of our repository

1. Log in to GitHub, visit the original repository page, and fork the original repository to your account.
2. Clone your fork onto your computer. (**$ git clone git://github.com/you/github-example-repo.git**)
3. Set up remote upstream. (**$ git remote add upstream git://github.com/pjcabrera/github-example-repo.git**)
4. Install any project dependencies.

# Day to day workflow

1. Fetch from upstream repo. (**$ git fetch upstream**)
2. Checkout and rebase the sprint branch. (**$ git checkout sprint-20150901; git rebase upstream/sprint-20150901**).
3. Install any new project dependencies.
4. Create a branch for a new feature. (**$ git checkout -b wip-featurenumber-short-feature-name**)
5. Develop on the new branch.
6. Frequently (once a day minimum), push your wip branch commits to your fork repo and to upstream. (**$ git push origin wip-featurenumber-short-feature-name; git push upstream wip-featurenumber-short-feature-name**) This will allow any developer to pull your branch to work on it if you are sick and unable to continue the work on the branch. _(Some call this the bus factor - a.k.a. how many people will have to be run over by a bus before work on the wip branch stops. A bus factor <= 1 is very bad. :)_
7. When you're ready to commit your changes, rebase the sprint branch. (**$ git rebase upstream/sprint-20150901**) This will bring in any changes made by other developers, such as their newly developed feature or hotfixes merged to the sprint branch.
8. Fix any conflicts from the rebase.
9. Install any new project dependencies.
10. Run all unit and integration tests.
11. Fix all failing tests, either by improving the test, or fixing the bug in the new code that caused the bug.
12. Stash changes (**$ git add new-file changed-file**)
13. Commit if all unit and integration tests pass. (**$ git commit -m "Commit message"**)
14. At any time, you can create a pull request on your wip branch to ask for help or advice. In the pull request description or in a comment, cc @github-username anyone you want to take a look, or paste the pull request URL in Slack. Pull requests on your wip branch should not be merged. They're for requesting help or input on work-in-progress. Close wip pull requests once you're done with the wip branch.
15. Repeat steps 5 through 13 until you're finished developing your feature.
16. Rebase the sprint branch one last time. (**$ git rebase upstream/sprint-20150901**)
17. Create your final feature branch. (**$ git checkout -b feature-featurenumber-short-feature-name**)
18. Squash your commits on the final feature branch. (**$ git rebase -i upstream/sprint-20150901**) Notice that this time there is an **-i** after **git rebase**. This lets you squash your commits by putting the word squash next to the commits to be squashed.
19. Push your final feature branch to your fork repo. (**$ git push origin feature-featurenumber-short-feature-name**)
20. On your Github fork repo, create a pull request. Github will see that your final feature branch is made against a forked repo and will create the pull request on the upstream repo. Developers on the upstream repo will then merge your pull request to the sprint branch.

For further reading, Atlassian has [a write up about the feature branch workflow.](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)