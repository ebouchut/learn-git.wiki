## Push to 2 remotes

Say I clone a repository from github.
```shell
git clone git@github.com/ebouchut/learning-git.git
```
Every time I push to the remote _origin_, I want to push instead to 2 repositories at the same time, 
both to github and bitbucket (which acts a secondary/backup git repository in this case).

```shell
git set-url --add --push origin git@github.com/ebouchut/learning-git.git
git set-url --add --push origin git@bitbucket.org/ebouchut/learning-git.git

git config  --local --get-regex remote.origin.\*
  remote.origin.url git@github.com:ebouchut/learning-git.git
  remote.origin.fetch +refs/heads/*:refs/remotes/origin/*
  remote.origin.pushurl git@github.com:ebouchut/learning-git.git
  remote.origin.pushurl ssh://git@bitbucket.org/ebouchut/learning-git.git
```

[Source](http://stackoverflow.com/questions/14290113/git-pushing-code-to-two-remotes/14290145#14290145)