Hello, fellow potatoes! As you know, we have some house rules when it comes to git. Unfortunately, we've had a few incidents where people didn't seem to quite understand what was going on, so let this be a point of reference. This is your friendly neighborhood guide on how to git safely, and it is here to help.

## House Rules

### Don't touch the master branch.

Never push directly to the master branch on Github. In other words, never run `git push origin master`. Also, as a general guideline, try not to make commits on the master branch on your local repository either. It'll simplify things for you.

### Create a new branch for each new feature.

From your local git repository, you can run `git branch` to see which branch you're on. From there, you can run `git branch <branch-name>` to create a new branch (except obviously replace `<branch-name>` with whatever you want to call your new branch). You can switch to the branch with `git checkout <branch-name>`. Alternatively, use `git checkout -b <branch-name>` to create a branch and immediately switch to it.

### Don't touch anybody else's branches.

Never push directly to a branch that you did not create on Github. If you would like to make changes to a branch, make another branch and push that instead. This is to simplify things.

### No merge commits.

Always rebase. Basically, you should never run `git merge` or `git pull` -- you can run `git pull` in master if you don't work on it. These commands create a weird little node in our branch called a "merge commit" that can cause endless pain down the road. Get the details on what you should do instead below.

### Somebody else must approve your pull requests.

After you've added all your changes and you push your branch to Github, you must create a pull request to apply your commits to the master branch. Don't accept your own pull requests.

## Walkthrough

### Creating a new branch.

This is step one. You probably want to branch off an updated version of `master`, so you should run the following commands:

    git fetch origin master
    git checkout -b <branch-name> origin/master

This will pretty much always work, and it has the added bonus that your branch will track the master branch. Meanwhile, if you used the following more traditional method:

    git checkout master
    git pull origin master
    git checkout -b <branch-name>

Problems might arise when you try to pull if you've made modifications to `master`. If you've only added commits at the tip of `master`, then you can try running `git reset --hard origin/master` before pulling. If this doesn't work, you can either try a force pull (`git pull -f origin master`) or go for a hail mary reset (`git reset --hard HEAD~20`).

Note that any of these solutions will destroy any changes you've made to `master`. You can save them by creating a new branch first (`git branch <branch-name`).

### Creating a Pull Request

After you've made all of your changes, you can push your branch to this repository by running `git push origin <branch-name>` or, if you're currently on the branch, just `git push`. Then, open up our [Github page](https://github.com/gavinksong/cs169-cucec#cs169-project-china-us-cultural-exchange-center) on your web browser. Switch over to your branch from the drop-down menu, and then click "New pull request".

### Rebasing

Once you've created your pull request, Github might tell you that it **can't automatically merge**. This means that there are "merge conflicts" (don't be confused), and these may occur if the master branch has updated since you last rebased. Run the following commands on your local machine:

    git fetch origin master
    git rebase origin/master <branch-name>

This will begin a rebase session. One by one, git will begin applying the new commits from your branch onto a copy of the updated `master` branch. If there are any conflicts, git will stop and ask you to resolve them. Run `git status` to see where the conflicts are. After you resolve the conflicts in a file, run `git add <filename>` to stage the changes. After you've resolved all conflicts, run `git rebase --continue`, and git will apply the modified commit to the branch. After git has applied all the commits, it will replace your old branch with this new rebased branch.

Now, you must push your rebased branch to Github. **However**, since rebasing is a process that inserts new commits in the middle of the branch and modifies commits at the tip of the branch, a vanilla `git push` won't work. Instead, you must perform a force push:

    git push -f origin <branch-name>

Normally, force pushing is ill-advised, but it's okay here since we promised not to touch each other's branches.

### Afterwards

After your pull request has either been merged or closed, kindly visit our [branches page](https://github.com/gavinksong/cs169-cucec/branches) and remove your branch. In fact, go ahead and remove any branch that is marked either **Merged** or **Closed**, while taking care not to touch any that are neither.

If you'd like to push additional changes, do NOT apply them to a branch that has already been merged. Instead, restart the cycle and follow the steps outlined here from the very beginning. If you do commit to an unusable branch on accident, please create a new branch and cherry-pick your commits onto it:

    git checkout -b <new-branch> origin/master
    git cherry-pick <commit-id>

You can cherry-pick multiple commits at a time. Alternatively, you can perform a rebase, which might be faster but slightly harder to understand:

    git checkout <old-branch>
    git rebase --onto origin/master HEAD~N

Replace N with the number of new commits that you've made since the branch was merged. This method will replace your old branch with the rebased branch. From here, if you've already deleted the branch on Github, you can push the branch to the repository as you normally would. If not, you can either force push the branch to the repo or create a new branch with `git checkout -b <branch-name>` and do a regular push.

## Tips

Just really quick, a few small commands that are really useful/lifesaving. You can look them up on your own.

- `git commit --amend`
- `git rebase -i`
- `git reflog`
- `git stash`

