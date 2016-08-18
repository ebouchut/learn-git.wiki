Git Log
=======

Pretty Log output
-----------------
Here is a useful alias to display the log. For each commit display the following:
* short SHA1 of the commit
* Author Name
* Any tags, branch names... (aka ref-names in git parlance) associated to the commit
* Commit message
* Relative date 

You only need to add it once like so:
```shell
git config --global  alias.plog "log --graph --format='%Cgreen%h %Cred%aN%Cblue%d%Creset %s %C(yellow)(%cr)%Creset'"
```
And then each time you type `git plog` you get a nicer log output.
> ![plog screenshot](https://github.com/ebouchut/learning-git/blob/master/plog.png)


List only my commits 
--------------------
It is based on the alias `plog` (see "Pretty Log" above), so if you have not already created it please do so beforehand.
Here is how to configure it once for your system.
```shell
git config--global alias.mine `!git plog --author="$(git config user.name) <$(git config user.email)>"'
```
From now on, you can use it like so.

```shell
git mine  # My commits on the current branch
git mine --since "one week ago" master # The commits I have made in master since one week ago
git mine master..develop  # My commits in develop that are not yet in master
```

List my today's commits
------------------------
This git alias lists the commits I made today since midnight.
It is based on the alias `plog` (see "Pretty Log" above), so if you have not already created it please do so beforehand.

```shell
# One time configuration
git config --global alias.today `!git plog --since=midnight --author="$(git config user.name) <$(git config user.email)>"'
```
You can then use it like so.
```shell
git today
```

List the commits I have made since the last 7 days
-------------------

This git alias lists the commits I made since the last 7 days.
It is based on the alias `plog` (see "Pretty Log" above), so if you have not already created it please do so beforehand.

```shell
# One time configuration
git config --global alias.today `!git plog --since "one week ago" --author="$(git config user.name) <$(git config user.email)>"'
```

You can then use it like so.
```shell
git week
```

Even more useful, have a look at the [git-standup](https://github.com/kamranahmedse/git-standup) utility to easily find the commits you (or someone else) have done for the last X days.

List commits present on the local branch but not on the remote branch
-----------------------------------------------------
For the sake of example let's assume we are on the local branch  `master` and the remote branch is `origin/master`.
Here is how the local branch (master) evolved compared to its remote counterpart (origin/master).

```Shell
git checkout master # For the sake of exampple

git log origin/master..master

# equivalent to 
#   git log --not origin/master master
# or 
#   git log @{u}..HEAD
# or 
#   git log @{u}..    # HEAD is implied when not mentioned
```

* *`@{u}`* denotes the remote branch (`origin/master` in this example). 
However using @{u} is a generic way to denote the remote branch whatever its name!
* *`HEAD`* denotes the current local branch. 
Likewise it is a generic way to denote the current branch whatever its name.

List commits present on the remote branch but not on the local branch
-----------------------------------------------------
For the sake of example let's assume we are on the local branch  `master` and the remote branch is `origin/master`.
Here is how the remote branch (origin/master) evolved compared to its local counterpart (master).

```Shell
git checkout master

git log master..origin/master

# equivalent to 
#   git log --not master origin/master
# or 
#   git log HEAD..@{u}   # HEAD denotes the current branch (master in this example)
# or 
#   git log ..@{u}    # HEAD is implied when not mentioned
```

* `@{u}` denotes the remote branch (`origin/master` in this example)
* `HEAD` denotes the current local branch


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


List file differences between 2 commits
----------------------------------------

For instance to list the differences between master and develop for the file `path/to/file`.

```Shell
git diff master..develop -- path/to/file
```

You can also list the differences on a commit by commit basis.

```Shell
git log -u master.develop -- path/to/file 
```


