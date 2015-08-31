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

### Each sprint branch will have one or more feature branches.

**feature-featurenumber-short-feature-name**

This is where feature development happens. Pull requests should be issued against the parent sprint branch.

_For the feature number, append the name of the feature tracking system to the feature number. For example, feature-jira100-short-feature-name for issue #100 tracked on JIRA, or feature-pt100-short-feature-name for a feature tracked on Pivotal Tracker, or feature-gh100-short-feature-name for a feature tracked as a GitHub issue. If your feature doesn't have a number (because it was sent in an email or other conversation), you could skip the number and just have the short feature name. But it would be best to track the feature request in a feature request system by copying the email there or writing there a summary of the conversation that started the feature request, then use that feature number for the feature branch._

# Quick Dos and Don’ts
Here’s the short version of what you need to know. Once you fork and clone the original repository code:

* **Never, ever, do anything in master branch.** The branch develop is the head of development, master is for stable releases! Create hotfix branches for hotfixes.
* **Don’t develop on the develop branch.** Always create feature branch specific to the issue you’re working on. Create this feature branch on the sprint branch to which the feature is assigned.
* **A single feature branch should represent changes related to a single issue.** If you decide to work on another issue, create another feature branch from the sprint branch.
* **Do not merge the upstream sprint branch with your feature branch**; rebase your branch on top of the upstream sprint branch. I will give example git commands later in this document.

# First steps for creating a working copy of our repository

1. Log in to GitHub, visit the original repository page, and fork the original repository to your account.
2. Clone your fork onto your computer. (**$ git clone git://github.com/you/github-example-repo.git**)
3. Set up remote upstream. (**$ git remote add upstream git://github.com/pjcabrera/github-example-repo.git**)
4. Install any project dependencies.
5. Run any required database migrations.

# Day to day workflow

1. Fetch from upstream repo. (**$ git fetch upstream**)
2. Checkout and rebase the sprint branch. (**$ git checkout sprint-20150901; git rebase upstream/sprint-20150901**).
3. Install any new project dependencies.
4. Run any required new database migrations.
5. Run any unit and integration tests.
5. Create a branch for a new issue (**$ git checkout -b feature-featurenumber-short-feature-name**)
6. Develop on the new branch.
7. When you're ready to commit your changes, rebase the sprint branch. (**$ git rebase upstream/sprint-20150901**) This will bring in any changes made by other developers, such as their newly developed feature or hotfixes merged to the sprint branch.
8. Fix any conflicts from the rebase.
9. Run any required new database migrations.
10. Run any unit and integration tests.
11. Fix any failing tests, either by improving the test, or fixing the bug in the code.
12. Stash changes (**$ git add new-file changed-file**)
13. Commit if all unit and integration tests pass. (**$ git commit -m "Commit message"**)
14. Repeat steps 6 through 13 until you're finished developing your feature.