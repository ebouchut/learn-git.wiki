**Table Of Content**

<!-- vim-markdown-toc GFM -->

* [Workflows](#workflows)
* [What is git flow?](#what-is-git-flow)
* [Setup](#setup)
  * [Install](#install)
    * [Windows and Linux](#windows-and-linux)
    * [MacOS](#macos)
  * [Configure](#configure)
* [Feature](#feature)
* [Release](#release)
* [Hotfix](#hotfix)
  * [Start a Hotfix](#start-a-hotfix)
    * [Example](#example)
    * [Equivalent Git Commands](#equivalent-git-commands)
  * [Publish a hotfix branch](#publish-a-hotfix-branch)
    * [Example](#example-1)
    * [Equivalent Git Commands](#equivalent-git-commands-1)
  * [Finish a Hotfix](#finish-a-hotfix)
    * [Example](#example-2)
    * [Equivalent Git Commands](#equivalent-git-commands-2)
* [Tags](#tags)

<!-- vim-markdown-toc -->

Workflows
----------

*Git flow* provides 3 workflows to make the following operations easier and smoother:

- **Feature**: [Add a **new feature** or **fix** a **non urgent bug**](#feature)
- **Release**: [**Release a new version**](#release)
- **Hotfix**: [**Fix** an **urgent bug** because something went wrong in production](#hotfix)


What is git flow?
-----------------

It is superset of git sub-commands starting with `git flow` that help automate the [above recurrent workflows](#workflows).
With *git flow*, you type less recurring and error prone boilerplate git commands in order to focus more on what you really need/love to do.


Setup
------

### Install

#### Windows and Linux

https://danielkummer.github.io/git-flow-cheatsheet/#setup

#### MacOS

```
brew install git-flow-avh
```
I prefer installing and using `git-flow-avh` instead of `git-flow` because it offers more features, like for instance the `--showcommands` option useful to see the underlying git commands `git-flow` is running.

### Configure

https://danielkummer.github.io/git-flow-cheatsheet/#getting_started

```
# First off, make sure you have both the develop and master branches available locally
git checkout develop
git checkout master

git flow init
```
Using the **default values** (in between square brackets in the screenshot below) is the recommended way to go except you if you have an existing project with a naming convention for branch(es) that differs from default git flow convention.

[[https://github.com/ebouchut/learning-git/blob/master/img/git_flow_init.png]]

FYI, this adds at least the following to the git config file (`.git/config`).

```
[gitflow "branch"]
        master = master
        develop = develop
[gitflow "prefix"]
        feature = feature/
        bugfix = bugfix/
        release = release/
        hotfix = hotfix/
        support = support/
        versiontag =
```


Feature
-------

This is how we **add a new feature or fix a non urgent bug** to the code base.  
For an urgent bug, like a bug in production that requires an immediate fix, use the [Hotfix workflow](#hotfix) instead.

[Here is a diagram that gives a visual representation of the flow](https://danielkummer.github.io/git-flow-cheatsheet/#features)

[TODO]

Release
--------

[Here is a diagram that gives a visual representation of the flow](https://danielkummer.github.io/git-flow-cheatsheet/#release)

[TODO]

Hotfix
------

We use this process when **something went wrong in production and needs to be fixed immediately**.

[Here is a diagram that gives a visual representation of the flow](https://danielkummer.github.io/git-flow-cheatsheet/#hotfixes)

### Start a Hotfix

A hotfix branch starts off  `master`.  
You don't have to checkout `master` beforehand because *git flow* does this for you (see below).

```Shell
git hotfix start A.B.C-n
# You are now on the branch hotfix/A.B.C-n  ready to commit fixes
```

#### Example

Here is how to start the first hotfix for the release `1.9.4`:
```
git flow hotfix start 1.9.4-1
# You are now on the branch hotfix/1.9.4-1  ready to commit fixes
```

#### Equivalent Git Commands

Here is the command _git flow_ runs under the hood to start the hotfix, so you don't have to:
```
git checkout -b hotfix/1.9.4-1 master
```

### Publish a hotfix branch

When a fixing an urgent bug requires several developper to commit code, you need to publish the hotfix branch (ie. push it to the remote repository).  
Your mileage may vary here, because this command does not exist in all `git flow` implementations, maybe because pushing a hotfix branch to the remote is not considered a use-case common enough.

```
git flow hotfix publish A.B.C
```

#### Example

The first hotfix for the release `1.9.4` is named `1.9.4-1` and the corresponding git branch is `hotfix/1.9.4-1`.
Here is how to push this hotfix branch to the remote `origin`.
```
git flow hotfix publish 1.9.4-1
```
If your git flow implementation does not provide the `publish` sub-command, then use the below corresponding git command as a workaround.

#### Equivalent Git Commands

Here are the git commands _git flow_ runs under the hood to publish the hotfix, so you don't have to:
```
git push origin hotfix/1.9.4-1
```


### Finish a Hotfix

You have just finished squashing this bug and are now ready to make the fix available in the branches `master` and `develop`.  
Ok, let's do it.

```
git hotfix finish A.B.C-n
```

Git flow runs the following git command under the hood when asked to finish a hotfix:

- **Merge** the hotfix branch `hotfix/A.B.C-n` **into `master`**
- Then, add the **tag** `A.B.C-n` on **`master`** with the annotation `vA.B.C-n`
- **Merge** the hotfix branch **into `develop`**
- Remove the hotfix branch locally

#### Example

Here is how to finish the hotfix branch `hotfix/1.9.4-1`:
```
git hotfix finish A.B.C-n
```

#### Equivalent Git Commands

Here are the git commands, _git flow_ runs under the hood to finish the hotfix, so you don't have to:
```
git checkout master  
git merge --no-ff hotfix/1.9.4-1
  
git tag -a 1.9.4-1 -m "v1.9.4-1"
  
git checkout develop  
git merge --no-ff hotfix/1.9.4-1
 
git branch -d hotfix/1.9.4-1
```


Tags
----

**Release candidate tags** `A.B.C-RCn` are added on the **release branch**.  
For instance the RC tag `1.9.4-RC1` is added on the release branch `release/1.9.4`.

**Hotfix tags** are **added** on the **`master`** branch  
eg. `1.9.4-1` (First hotfix for release v1.9.4)  
*Git flow* adds the tag for you when you finish the hotfix, so you don't have to!

**Release tags** are added on the **`master`** branch  
eg. `1.9.4` (release v1.9.4)  
*Git flow* adds the tag for you when you finish a release, so you don't have to!

The table below summarises this.

| Type of Tag       | Added on branch                  | Naming Convention | Name Example |
| :---              | :---                             | :---              | :---         |
| Release Candidate | Release Branch (`release/1.9.4`) | `A.B.C-RCn`       | `1.9.4-RC1`  |
| Release           | `master`                         | `A.B.C`           | `1.9.4`      |
| Hotfix            | `master`                         | `A.B.C-n`         | `1.9.4-1`    |



