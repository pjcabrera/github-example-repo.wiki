This document describes the day to day workflow we will have on GitHub. But first let’s discuss the repository branch structure.

# Repository branch structure

### The repository will have 2 major branches:

**master**

This branch tracks the released code. Release tags are created off of it. No development commits should be made against master branch.

**develop**

This is where ongoing development feature branches live. Maintenance and feature branches are created from this branch. No development commits should be made against develop branch. Only merges from individual feature branches and from master are allowed.

### Branch **develop** will have a number of maintenance branches.

**2.0.x**

Maintenance branches will be created from the develop branch as part of release planning. Maintenance branches will be merged to master to make a new release.

### Maintenance branches will have several hotfix branches, as needed.

**hotfix-short-hotfix-name**

This is where hotfix development happens. Pull requests should be issued against the current maintenance branch. Once merged to the maintenance branch, the hotfix branch should be merged to develop.

### The **develop** branch will have one or more feature branches.

**feature-featurenumber**

The feature branches is where feature development happens. Pull requests should be issued from the feature branch against the develop branch.

_For the feature number, append the feature ID from the feature tracking system. If your feature doesn't have a number (because it was sent in an email or other conversation), you could skip the number and just have the short feature name. But it would be best to track the feature request in a feature request system by copying the email there or writing there a summary of the conversation that started the feature request, then use that feature number for the feature branch._

# Quick Dos and Don’ts

Here’s the short version of what you need to know. Once you fork and clone the original repository code:

* **Never, ever, do anything in master branch.** The branch develop is the head of development, master is for stable releases! Create hotfix branches on the current maintenance branch.
* **Don’t develop on the develop branch.** Always create a feature branch specific to the issue you’re working on.
* **A single feature branch should represent changes related to a single issue.** If you decide to work on another issue, create another feature branch from the develop branch.
* **Do not merge the develop branch with your feature branch**; rebase your branch on top of the develop branch. See the example commands in the day to day workflow section.

# First steps for creating a working copy of our repository

1. Log in to GitHub, visit the original repository page, and clone it onto your computer. (**$ git clone git://github.com/pjcabrera/github-example-repo.git**)
2. Checkout the develop branch (**$ git checkout -b develop origin/develop**)
3. Install any project dependencies.

# Day to day workflow

1. Make sure you're on the develop branch and rebase from the GitHub repo. (**$ git rebase develop**)
2. Install any new project dependencies.
4. Create a branch for a new feature. (**$ git checkout -b feature-featurenumber**)
5. Develop on the new branch.
7. When you're ready to commit your changes, rebase the develop branch over your feature branch. (**$ git rebase develop**) This will bring in any changes made by other developers, such as their newly developed features or hotfixes merged from the current maintenance branch.
8. Fix any conflicts from the rebase.
9. Install any new project dependencies.
10. Run all unit and integration tests.
11. Fix all failing tests, either by improving the test, or fixing the bug in the new code that caused the bug.
12. Stash changes (**$ git add new-file changed-file**)
13. Commit if all unit and integration tests pass. (**$ git commit -m "Commit message"**)
14. Once you make your first commit, push your branch to the GitHub repo. (**$ git push -u origin feature-featurenumber**) Frequently (once a day minimum), push your feature branch commits to the GitHub repo. (**$ git push**) This will allow any developer to pull your branch to work on it if you are sick and unable to continue the work on the branch. _(Some call this the bus factor - a.k.a. how many people will have to be run over by a bus before work on the feature branch stops. A bus factor <= 1 is very bad. :)_
15. At any time, you can create a pull request on your feature branch to ask for help or advice. In the pull request description or in a comment, cc @github-username anyone you want to take a look, or paste the pull request URL in Slack.
16. Repeat steps 5 through 13 until you're finished developing your feature.
17. Make a comment on your pull request to inform that your work is ready to be reviewed and merged to the develop branch. Other developers will review, and the team lead will merge your changes to the develop branch.

For further reading, Atlassian has [a write up about a similar workflow called the Gitflow workflow.](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) The Atlassian [Git tutorial](https://www.atlassian.com/git/tutorials/) also provides a good overview of different use cases and workflows.