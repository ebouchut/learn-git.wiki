Tags
=====

A git tag is kind of a _bookmark_ that references a specific commit.
A good rule of thumb is not to use the same name for a tag and a branch.

List existing tags
------------------

```shell
git tag
  v0.9
  v1.0
  v1.1
  v1.2
```

Create a tag
------------
Here is how to create a tag named `inception` to make it reference the commit with the SHA1 `1337`.

```shell
git tag -a inception 1337
```

Local tags are not pushed to remotes by default when doing `git push`.

Delete a local tag
-------------------
Here is how to remove the local tag `inception`.
```shell
git tag -d inception
```

Pushing all tags to a remote
-----------------------------
Here is how to push all local tags to the remote ` origin`.
```shell
git push --tags origin
```

Push a single tag to a remote
-----------------------------
Here is how to push all local tags to the remote ` origin`.
```shell
git push --tags origin
```

Delete a remote tag
-------------------
Here is how to remove the tag `inception` from the remote ` origin`.
```shell
git push origin :inception
```
This basically says push noting (on the left side of the colon sign `:`) to the remote tag  named `inception` (on the right side of the colon sign (`:` ).

