Hello, fellow potatoes! This tutorial is a simplified version of Git Practices. If you want an in-depth approach, check out Gavin's Git Practices page. With that, let's begin.

    git fetch origin master
    git checkout -b <feature-name> origin/master

Work on your feature, adding changes and making commits. Once this is finished, push your branch to `origin`.

    git push

Then, make a pull request (see Github Practices if you don't know how). If Github tells you that your changes cannot be merged, then from your feature branch run:

    git pull -r

If there is a conflict, resolve them and use `git add` to stage them. Then, `git rebase --continue`. Repeat until the rebase session ends.

    git push -f

Now, go back to beginning and begin working on a new feature. :)
***

### NOTES
- If you are checking out somebody else's branch, don't assume that all of the commands above will work. Go to Git Practices.
- Never work on a branch after its pull request is accepted. If you do, go to Git Practices. 
- The above commands are only guaranteed to work if you follow all of them exactly without switching branches. If this is not the case, go to Git Practices.
- If anything else goes wrong, go to Git Practices or ask the team for help.
- This page was initially brought to you by Emilio.