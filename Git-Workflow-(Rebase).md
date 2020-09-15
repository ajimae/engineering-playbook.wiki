## Setup
To get set up you need to clone the project repository (we’ll call this origin), by default this operation will add a remote in your local cloned repository that points back to upstream.

1. Clone the master or default branch to your local machine. By default, when you clone a repository Git will automatically create a remote called origin that points back to the clone source.

```git
git clone https://github.com/ajimae/engineering-playbook.git && cd engineering-playbook
```

2. New feature branch(es) can be added by using the `master` or the specified `default branch` as a blueprint by running:
```txt
git checkout -b newBranchName
```

3. All changes can now be made in the `newBranchName`, once done, all the new changes must be committed by executing
```txt
git commit -m "
. . .
"
```
4. Next, we then checkout to the `master` or `default branch` and update the branch by executing the command:
```txt
git fetch && git pull origin master | default branch
```

5. Then we can checkout into the `newBranchName` and then rebase/squash the `newBranchName` on the `origin/master` or `origin/default` branch by executing
```txt
git rebase master | branch master
```

6. Step 6. might introduce a conflict, ensure all conflicts are properly resolved and then you can update the branch by executing
```txt
git add .
git rebase --continue
```
if no more conflict exists, then the updated branch can then be committed and pushed to `origin` (upstream).

## Git Rebase

Rebase is one of several Git commands that integrates changes from one branch onto another. (Another command is merge.) Rebase can be a very destructive operation. It literally rewrites Git commit history, which is a big no-no in most cases. It does, however, offer some advantages, including a way to cleanly incorporate new code into a feature branch and a way to keep meaningless commit history out of a repository’s master branch. The end result is a linear commit history on the master branch, which makes it easier to see how the code evolved.

Rebase can be run in “interactive” mode. An interactive rebase operation allows you to squash your commits, combining many commits into fewer, or even one singular commit. There are several reasons you might want to do this. If you have many commits in your branch and merge your branch into master, all of these commits will end up in master (possibly with a merge commit). In some cases that’s desirable, but what if your branch has a lot of commits that contain minor fixes? You could end up with a commit history that looks like this:

```txt
4d7269c (HEAD -> issue-1) added missing semicolon, lol
ae37a28 my code is broken
30cd73d syntax error ugh
cf5ff68 syntax error2
44962e5 syntax error
26a6423 Broke linter
2a9a75d Fix issue in method
7d0be0e Get tests passing
bd23847 Add some more code
8f34218 Implement feature XYZ
4cb7063 (master) Initial commit
```

And that’s not the most egregious example of meaningless commit histories I’ve seen!
It’s a good practice to commit often so that you can roll back changes in small increments if needed. But those small, incremental changes are only meaningful in the context of the branch you’re developing on. In other words, each branch should only contain commits relevant to the implementation of a single feature (or bug fix). The consumers of your code (i.e., other developers on the project) are interested in your working code, not the fact that it took you 35 commits to get your code to a working state. Put another way, nobody cares about what it took for you to get your code working, they just want your finished product. Merging a history like the one above into master results in a lot of non-valuable noise. It’s like handing in a term paper to your teacher with all of your notes and rough drafts stapled to it.
By squashing your commits, you keep your end result but get rid of the extraneous commits. If the commit log above was your “before,” this is your “after:”

```txt
c27766b (HEAD -> issue-1) Implement feature XYZ
4cb7063 (master) Initial commit
```

Now, the entire implementation of your feature is contained in one commit. From the master branch perspective, each commit on the branch is a complete implementation of one feature. Put another way, the master branch shows a linear history of implemented features. If you introduced a feature but now need to roll it back, you have only have to revert one commit.


### Further reading
[`Rebasing`](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)<br>
[`Merge vs Rebase`](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)<br/>
[`Git Rebase`](https://randyfay.com/content/rebase-workflow-git)<br/>
[`A Better Git Workflow`](https://www.youtube.com/watch?time_continue=9&v=f1wnYdLEpgI&feature=emb_title)