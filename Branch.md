## Removing a Local Branch

To remove a local branch (say my_branch) from my local git repository:

```shell
git branch -d my_branch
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
