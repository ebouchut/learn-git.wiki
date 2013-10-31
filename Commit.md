# Commit

In this section 
* **`<commit-ish>`** denotes any revision that refers to a commit.
To learn more, [read this](http://stackoverflow.com/a/18605496/386517).

## How to refer to a commit

See [girevisions(7)](https://www.kernel.org/pub/software/scm/git/docs/gitrevisions.html) 
and [Revisions Selection in the Pro-Git book](http://git-scm.com/book/en/Git-Tools-Revision-Selection).


## Convert a Ref-name into a SHA1, back and forth

To get the SHA1 that corresponds to a ref-name like _master_.

```Shell
# Convert ref-name ==> SHA1
# master ==> 43dc2f87931f720f348c9a6ab4c67aa825afac18

git rev-parse master
43dc2f87931f720f348c9a6ab4c67aa825afac18
```
You can also use this to get the SHA1 of a tag.

To get the list of ref-names that correspond to a SHA1:
```Shell
# Convert SHA1 ==> ref-name(s)
# 43dc2f87931f720f348c9a6ab4c67aa825afac18 ==> master

git name-rev --name-only 43dc2f87931f720f348c9a6ab4c67aa825afac18
master

git describe --all --contains 43dc2f87931f720f348c9a6ab4c67aa825afac18
master
```



## List all the files in a commit

`git ls-tree --name-only -r  <commit-ish>`

```
git ls-tree --name-only -r HEAD

README.md
LICENSE
```
In the above example, the commit referenced by HEAD contains 2 files `README.md`and `LICENSE`


## List the files modified in a commit

`git diff-tree --no-commit-id --name-only -r  <commit-ish>`

```
git diff-tree --no-commit-id --name-only -r  HEAD

README.md
```
Here the only file modified in the commit referenced by HEAD is `README.md`.