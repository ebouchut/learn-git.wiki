# Commit

In this section 
* **`<commit-ish>`** denotes any revision that refers to a commit.
To learn more, [read this](http://stackoverflow.com/a/18605496/386517).

## How to refer to a commit

See [girevisions(7)](https://www.kernel.org/pub/software/scm/git/docs/gitrevisions.html) 
and [Revisions Selection in the Pro-Git book](http://git-scm.com/book/en/Git-Tools-Revision-Selection).


## List all the files in a commit

`git ls-tree --name-only -r  <commit-ish>`

```
git ls-tree --name-only -r HEAD

README.md
LICENSE
```
In the above example, the commit referenced by HEAD contains 2 files `README.md`and `LICENSE`


## List the files modified in a commit

`git diff-tree --no-commit-id --name-only -r  <commit-ish>̀  

```
git diff-tree --no-commit-id --name-only -r  HEAD

README.md
```
Here the only file modified in the commit referenced by HEAD is `README.md`.