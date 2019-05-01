## What is a Workflow?

A Workflow is the process in which we create code locally, push it to the next environment for testing, and finally on to production for the User to see.

Due to the small size of this project at the current time, our Workflow will be relatively simple.  For now, we will only have a `local` -> `dev` workflow until we are ready to move to hosting a live app.

## What Workflow We Follow

When starting a new User Story or Feature, follow the instructions below:

**Note**: I will be using `Git aliases` as defined in [[Git Config|git-config]]

**Note**: If this is your first time here, make sure you have cloned the repo to your directory first

1. Update local master
```
git sync reset
```
2. Create a new branch from master
```
git co -b <BRANCH NAME>
```
3. Make your code changes
4. Commit your changes to your branch
```
git add . # or <FILE/DIRECTORY NAMES>
git commit -m "<COMMIT MESSAGE>"
```
7. Initial Push (Submit) of PR
```
git review <BRANCH NAME>
```
8. Subsequent PR Pushes
```
git add . # or <FILE/DIRECTORY NAMES>
git commit -m "<COMMIT MESSAGE>"
git push
```

### Merge Conflicts

If you find your PR is stuck behind a merge conflict, do the following:

1. Make sure your master branch is up to date.  First, stash any changes you have yet to commit, then run
```
git sync reset
```
2. Checkout the branch of the PR
```
git co <BRANCH NAME>
```
3. Merge new commits in to local branch
```
git merge origin/master
```
4. Resolve conflicts listed in Terminal, stage the updated files, and commit the result
```
git add . # or <FILE/DIRECTORY NAMES>
git commit -m "merge master"
```
5. Push the merged changes
```
git push
```
