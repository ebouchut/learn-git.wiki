
## Extract a folder in a Separate Branch

Assuming we have a monorepo named `client-server-repo`, ie. a single git repository, containing the code for both the server and client.
You want to extract the client code in another branch named for instance `client`.
> The below command splits the `client/` folder in a `client` branch.
That is the `client` branch will only contain the commits related to the `client/` folder.

```shell
cd $DEV/client-server-repo

git checkout master
git subtree split --prefix=client -b client
```
We are now ready to push the `client` branch to a new repository.

## Create a new Repository out of the Extracted Branch

TODO: Give a bit of context

```shell
cd $DEV
mkdir client-repo
cd client-repo

git init --bare

cd $DEV/client-server-repo
git push $DEV/client-repo client:master
```

TODO: See https://lostechies.com/johnteague/2014/04/04/using-git-subtrees-to-split-a-repository/