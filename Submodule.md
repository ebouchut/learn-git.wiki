## Updating a submodule (git version >= 1.8.2)

Here is how to update the existing git submodule located in `source/css/pygments-css`.
```shell
git submodule update --remote --merge source/css/pygments-css
```

To update all the submodules in a row, do not specify any module name.

[Source](http://stackoverflow.com/a/21195182/386517)


## Update a Submodule (git version <= 1.8.2)

Here is how to update the existing git submodule located in `source/css/pygments-css`.
```shell
git submodule  
  232c5d1112e05011ccd97e6172ea2d23ec0f2440 source/css/pygments-css (heads/master)
```


* Go to the module directory
```shell
cd source/css/pygments-css
```
You can note the git commands we run here are connected to the submodule's remote.
```shell
git remote -v
  origin	git@github.com:ebouchut/pygments-css.git (fetch)
  origin	git@github.com:ebouchut/pygments-css.git (push) 
```

* Pull the latest modifications from the branch (`master` in my case)
```shell
git pull origin master

  From github.com:ebouchut/pygments-css
   * branch            master     -> FETCH_HEAD
  Updating 232c5d1..458696b
  Fast-forward
   README.rst   |   4 ++--
   autumn.css   | 116 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++----------------------------------------------------------
   borland.css  |  92 ++++++++++++++++++++++++++++++++++++++++++++++----------------------------------------------
   bw.css       |  68 ++++++++++++++++++++++++++++++++++----------------------------------
   colorful.css | 122 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-------------------------------------------------------------
   default.css  | 124 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++--------------------------------------------------------------
   emacs.css    | 122 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-------------------------------------------------------------
   friendly.css | 122 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-------------------------------------------------------------
   fruity.css   | 138 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++---------------------------------------------------------------------
   github.css   | 122 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-------------------------------------------------------------
   manni.css    | 122 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-------------------------------------------------------------
   monokai.css  | 126 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++---------------------------------------------------------------
   murphy.css   | 122 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-------------------------------------------------------------
   native.css   | 138 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++---------------------------------------------------------------------
   pastie.css   | 120 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++------------------------------------------------------------
   perldoc.css  | 116 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++----------------------------------------------------------
   tango.css    | 138 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++---------------------------------------------------------------------
   trac.css     | 118 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-----------------------------------------------------------
   vim.css      | 138 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++---------------------------------------------------------------------
   vs.css       |  66 +++++++++++++++++++++++++++++++++---------------------------------
 zenburn.css  |   2 +-
   21 files changed, 1118 insertions(+), 1118 deletions(-)
```

* Go to the main project (the one containing the submodule)
```shell
cd ../../..           # Back to the main project
```

* Commit the updated submodule
```shell
git add source/css/pygments-css   # Add the updated module
git commit -m "Update submodule pygments-css to the latest version"
```
* Push upstream
```shell
git push
```

[Source](http://stackoverflow.com/questions/5828324/update-git-submodule/5828561#5828561)

