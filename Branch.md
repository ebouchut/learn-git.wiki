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
