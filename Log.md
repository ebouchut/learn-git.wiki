Git Log
=======

List commits in between a tag and the tip of a branch
-----------------------------------------------------
List the commits in between the tag `1.7.0.22` (excluded) and the tip of the `master` branch (included), that is the commits that are on `master` but not on `1.7.0.22`.
```Shell
git log 1.7.0.22..master

# which is equivalent to 
#   git log ^1.7.0.22  master
# or 
#   git log master --not 1.7.0.22
```

## List files in the repository 

### List files in the repository for the current branch

```Shell
git ls-files  

#  git ls-files -r HEAD --name-only   # a more verbose alternative
```

### List files in the repository for a given branch

List the files in the repository for the branch `my_branch`.

```Shell
git ls-files -r my_branch --name-only 
```

Source: http://superuser.com/a/429694/67956