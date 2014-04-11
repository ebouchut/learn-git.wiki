## Creating a Local Branch

```shell
git branch my_branch
```


## List the Local Branches
## What is the current Branch?

The below command list the local branches and gives you a hint about the branch you are currently sitting on. 
```shell
git branch
 * master
   my_branch
```
There are 2 local branches `master`and `my_branch`.
The star next to `master` indicates it is the current branch.


## List the Remote Branches

```shell
git branch -r
  origin/batch-to-cassandra
  origin/json-serialization-tests
  origin/master
```
Each remote branch is prefixed with the remote name followed by a slash ('/').


## Jumping on a Branch

To change the current change and switch to the branch `my_branch`:

```shell
git checkout my_branch
```


## Removing a Local Branch

To remove a local branch (say my_branch) from my local git repository:

```shell
git branch -d my_branch
```

Up until a local branch has been merged in somewhere else git refuses to remove it.
If you are sure about what you are doing, you can ask git to force its removal it using the option capital `D`.
```shell
git branch -D my_branch
```


## Removing a Remote Branch

To remove a branch from the remote repository. Say for instance, I want to remove `my_branch` from the remote repository named `origin`:

```shell
git push --delete origin my_branch
```
If you are using an old version of git and the previous command did not work saying the `--delete` option is not supported, use the following command instead.
```shell
git push origin :my_branch
```
Please note the colon `:` preceding the name of the branch. 
The colon acts as a separator in between the name of the local branch to push and the name of the remote branch where to push it.
In the example above pushing nothing (no local branch) to the remote branch `my_branch` has the effect of removing the remote branch `my_branch`.


## Removing Stale Branches

When a remote branch that you previously pulled off, has been removed from the remote repository (say `origin` in our example), your local remote cache contains a stale reference to a branch no longer exists on the remote. 
To clean things up, use this:
```shell
git remote prune origin
```


## Renaming a Local Branch

To rename the local branch `old` to `new`, proceed as follows:
```shell
git branch -m old new
```


## Renaming both a Local and Remote Branch

Say you want to rename the branch `old` to `new`.
This branch also exists on the remote repository named `origin`.

* Rename the local branch (old -> new)
```shell
git branch -m old new
```

* Delete the remote branch (old)
```shell
git push origin :old          # if git version < 1.7.0
git push origin --delete old  # if git version >= 1.7.0
```
No need to say that as this branch is public, this may cause problem if someone has cloned the repository and is working on this branch. Coordinate in advance with users working with this branch to reduce the impact"

* Push the renamed branch (new)
```shell
git push -u origin new
```


## Creating a Branch after the fact

Sometimes you forgot to create a branch, and decide later on to create it after the fact.

* First thing is to spot the commit you want to create the branch from and use its SHA1 (say `a123456` for the sake of example) in the command below.

* Then create the branch 
```shell
git branch my-branch
```

* And restore the state of the working directory and the staging area as of commit `a123456` (where you want the branch `my-branch` to start from)  
```shell
git reset --hard a123456
```


## Rebasing a Branch

Say I want to rebase the branch `master` onto `my_branch`.

```shell
git checkout master  # To make sure you are on the branch you want to rebase
git rebase my_branch # Which branch you want to rebase the current branch (master) onto

#  Fast forward my_branch
git checkout my_branch
git merge master
```

There is another variant to do the same thing. 
```shell
git rebase my_branch master  # works whatever branch you are on

#  Fast forward my_branch
git checkout my_branch
git merge master
```

Sources:
* [Pro-Git](http://git-scm.com/book/en/Git-Branching-Rebasing)
* [Visual demonstration of what a git rebase does](http://www.wei-wang.com/ExplainGitWithD3/#)  (click git rebase)


## Keeping merge commits when doing a git pull --rebase

Say you are on `master` and merge in the feature branch `my_branch`, like so:

```shell
git checkout master
git merge --no-ff my_branch
```
The commit at the tip of the master branch is a merge commit saying "Merge branch my_branch into master".

You now want to push your changes upstream (ie. push master up to origin/master).
But `origin/master` has moved since the last time you pulled it off.
To be able to push, you first need to pull `origin/master`.

But, if you do `git pull --rebase`, you will notice the merge commit(s) gets removed.
This default behaviour is a bit annoying at first, here is the workaround to keep the merge commits.

Instead of `git pull --rebase` you need to do this 2 steps process:

1. fetch (origin/master)
2. rebase master (against origin/master) using the magic incantation `-p` asking git to preserve the merge commit(s)

```shell
# git checkout master
git fetch
git rebase -p origin/master
```

As far as I know, there is no shorter way to do this.

[Source](http://notes.envato.com/developers/rebasing-merge-commits-in-git/)


## Tracking a Remote Branch

Here is how to make the existing local branch `my_branch` to track the remote branch `origin/my_branch`,
depending on the version of git you are using:

* git version >= 1.8

```shell
# This is the shorter form
git branch -u origin/my_branch my_branch

# or the longer and more verbose form (which does the same thing)
git branch --set-upstream-to=origin/my_branch my_branch
```

* git version >= 1.7.0 

```shell
git branch --set-upstream my_branch origin/my_branch
```

## Listing Tracked Branches

```shell
git branch -lvv    # "lvv" as in  list verbose verbose

* my_branch 479916b [origin/my_branch] Fix typo
  master    6209803                    
```

The branch `my_branch` is configured to track `origin/my_branch`.

[Source](http://serverfault.com/questions/175052/how-to-tell-which-local-branch-is-tracking-which-remote-branch-in-git)


## Stop Tracking a Remote Branch

Assuming you want to no longer track the branch `my_branch` from the remote `origin`.
Here is how to do this depending on the version of git you are using.

```shell
# git version < 1.8

git config --unset branch.my_branch.remote
git config --unset branch.my_branch.merge
```

```shell
# git version >= 1.8
git branch --unset-upstream my_branch
```

You may also want to remove you local cache of the remote branch.
This does *not* delete `my_branch` on the remote `origin`.
```shell
git branch -d -r origin/my_branch
```

## Comparing Branches across Repositories

When you want to compare branches from different github repositories **none of the repository being a fork of the other**.
I did not manage to find a way to do this using Github's UI.
I needed to go back to git's CLI to do this and here is my recipe.

Say I need to compare the differences between branch `branch1` from `user1/repo1` and `branch2`from `user2/repo2`.

```shell
# Clone the user1/repo1 (assuming we have write permission on this one)
git clone git@github.com:user1/repo1.git

cd repo1

# Add a remote named repo2 pointing to user2/repo2
git remote add user2 https://github.com/user2/repo2.git

# Populate user2 the the local cache of the remote repository user2/repo2
git fetch user2


# Comparing branches now.

# Changes in branch2 that are not in branch1
git log --oneline --decorate --graph origin/branch1..user2/branch2

# Changes in branch1 that are not in branch2
git log --oneline --decorate --graph origin/branch2..user2/branch1
```
