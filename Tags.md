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
When using the `-a` option, the tag contains the creation date, creator name and e-mail.

Local **tags are not pushed by default** to remote repositories  when doing `git push`.

Delete a local tag
-------------------
Here is how to remove the local tag `inception`.
```shell
git tag -d inception
```
Push a single tag to a remote
-----------------------------
Here is how to push the local tag named `inception` to the remote ` origin`.
```shell
git push origin inception
```

Pushing all tags to a remote
-----------------------------
Here is how to push all local tags to the remote ` origin`.
```shell
git push --tags origin
```
You should not push all your local tags to remote repository, but pick only specific tags.

Delete a remote tag
-------------------
Here is how to remove the tag `inception` from the remote ` origin`.
```shell
git push origin :inception
```
This basically says push noting (on the left side of the colon sign `:`) to the remote tag  named `inception` (on the right side of the colon sign (`:` ).

