# Log


## List files in the repository 

###List files in the repository for the current branch

```shell
git ls-files  

#  git ls-files -r HEAD --name-only   # a more verbose alternative
```

### List files in the repository for a given branch

List the files in the repository for the branch `my_branch`.

```shell
#  git ls-files -r my_branch --name-only 
```

Source: http://superuser.com/a/429694/67956