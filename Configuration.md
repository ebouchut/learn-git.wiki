 
## Say git who you are

First thing first, you need to tell git who you are. 
But you only need to do this _once_, so that it remembers 
and uses this afterwards anytime it needs your name and email,
like for instance when you commit.

    git config --global user.name  'Marthy Mc Fly'
    git config --global user.email marty@bttf.com


## Colour

Switching to colour mode really pays off when you are staring at the output 
of git status all day long.

    git config --global color.ui true


## Merge Tool

Configure git to use your preferred merge tool, which is `meld` in my case:

```Shell
git config --global  merge.tool meld
```

Later on when a conflict arises, ask git to launch your merge tool to resolve the conflict like so:
```Shell
git mergetool
```


## Disable fast-forward during merges

You should do this once in your repository to preserve the entire commit history and properly track file changes when you merge.

```Shell
git config --add merge.ff false
```

## Ignoring Files and Folders

[[Read More|Ignoring Files and Folders]]

## More

To read more about git's configuration:

* [Pro Git][progit_config]
* [Git Immersion][gitimmersion_config]



[progit_config]: http://progit.org/book/ch1-5.html "Pro Git Configuration"
[gitimmersion_config]: http://gitimmersion.com/lab_01.html "Git immersion Config"
