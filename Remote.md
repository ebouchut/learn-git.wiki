## Push to 2 remotes

Say I clone a repository from github.
```shell
git clone git@github.com/ebouchut/learning-git.git
```
Every time I push to the remote _origin_, I want instead to push to 2 repositories at the same time, 
both to github (the one I cloned from) and bitbucket (which acts a secondary/backup git repository in this case). 

Here is how to do this:
```shell
git set-url --add --push origin git@github.com/ebouchut/learning-git.git
git set-url --add --push origin git@bitbucket.org/ebouchut/learning-git.git
```

This adds 2 push urls `remote.origin.pushurl` , the first one for github (`git@github.com:ebouchut/learning-git.git`) the second one for bitbucket (`ssh://git@bitbucket.org/ebouchut/learning-git.git`).
Adding a `remote.origin.pushurl` overrides the default `remote.origin.url` for the push action.

```shell
git config  --local --get-regex remote.origin.\*
  remote.origin.url git@github.com:ebouchut/learning-git.git
  remote.origin.fetch +refs/heads/*:refs/remotes/origin/*
  remote.origin.pushurl git@github.com:ebouchut/learning-git.git
  remote.origin.pushurl ssh://git@bitbucket.org/ebouchut/learning-git.git
```

[Source](http://stackoverflow.com/questions/14290113/git-pushing-code-to-two-remotes/14290145#14290145)