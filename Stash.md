
Keep files aside (stash)
-------------------------

Say you want to set aside your current work in order to fix a bug, or jump on another branch temporarily then come back to what you were doing later on.
The stash git subcommand offers you  way to keep aside the files of the working area.

In the example below, my repository is _dirty_. 
There are two files that I'm currently working on `README.md` (tracked ie. under version control) and `LICENSE.md` (which is fresh new, not under version that is an untracked file). 

```shell
git status

On branch master
Your branch is up-to-date with 'origin/master'.
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   README.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	LICENSE.md
```

By default `git stash` only sets aside the *tracked* files like `README.md`, but not the files that have never been committed yet like `LICENSE.md`.
```shell
git stash

git status
On branch master
Your branch is up-to-date with 'origin/master'.
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	LICENSE.md

nothing added to commit but untracked files present (use "git add" to track)
```

If instead I want to stash both tracked and untracked files, that is all my current work in progress (both `README.md` and `LICENSE.md`) I need to use the `-u` flag, like so:
```shell
$ git stash -u

$ git status

On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean
```

### What is in a stash?

Let's figure out what is in a stash.

```Shell
git show --pretty=raw 'stash@{0}'

commit 117aaf20731f00690333ea9153c40f9b21d27614
tree 43508b511248e29895e0e4b285f1bcb3dd882e94
parent aeb70d42b12bcf1a60fd050ab737f4e826e7c0fc
parent fb98a74bf5d4e3772aae0eef82757935882af9d1
parent 7528cdcf038ee887b6a9a8fa39880ec24617dc2f
author    Eric Bouchut <ebouchut@gmail.com> 1549981976 +0100
committer Eric Bouchut <ebouchut@gmail.com> 1549981976 +0100

    WIP on bugfix/feature-z: aeb70d42 Merge branch 'release/1.10.5' into develop
```

When adding a stash, git creates a *stash commit*, pushes it on top of the stash stack.
This shifts existing stash entries downwards.
The reference **`stash@{0}`** always denotes the **top of the stash stack** (ie. its most recent entry).
Of course, each time you stash something else it is pushed downwards, `stash@{1}`, `stash@{2}`, and so on.

A stash commit is a merge commit with **3 parents** (let's call them `W`, `I`, and `U` for now). 
You can take a look at the parents in the output of the above `git show` command.
Each one holds specific information **at the time the stash was created**.

where:
- `W` = **Working Dir** reference.  
 The **`stash@{0}^1`**  reference denotes the **first** parent of the stash commit.  
 This was the current commit (`HEAD`) at the time of the stash.
- `I` = **Index** commit:  
  The **`stash@{0}^2`**  revision is the **second** parent of the stash commit.  
  It is a commit with the change sets present in the Index at the time of the stash.  
  The _Index_ is aka. as the _staging area_. This is where the files you `git add` are stored before they can be committed.
- `U` = **Untracked** Files:  
  The revision **`stash@{0}^3`** denotes the **third** parent.
  This is a commit with the untracked files present in the working tree at the time of the stash.
  It is created only when you use `git stash` with the `-u` option.
  The untracked files are files that git does not know yet (ie. not under version control) not in the Index, nor in the repository.
```
                    o     stash@{0}  (stash commit)
                   /|\
                  / | \
stash@{0}^3      o  |  o stash@{0}^2  (Index state)
(Untracked files)   |  | fb98a74
 7528cdc            | /
                    |/      
               HEAD o    stash@{0}^1 (Working Dir state)
                         aeb70d4
```

### List untracked files in a stash

Before git version 2.32, you can use the following 2 options:

```Shell
git show --name-status 'stash@{0}^3:'
```

```Shell
git ls-tree -r 'stash@{0}^3' --name-only
```

From [git version 2.32](https://github.com/git/git/blob/v2.32.0/Documentation/RelNotes/2.32.0.txt#L30) onwards `git show` now has the `--only-untracked` option to list the untracked files of a stash.

```Shell
git stash show --only-untracked --name-only 'stash@{0}'
```

