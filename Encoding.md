fatal: CRLF would be replaced by LF in file
--------------------------------------------

When trying to add a file that contains `CR+LF`to the index (staging area), git refuses to do it and displays this fatal error 
`fatal: CRLF would be replaced by LF in file_with_crlf.txt`

```Shell
git add file_with_crlf.txt
Error: fatal: CRLF would be replaced by LF in file_with_crlf.txt
```

FYI, I'm running git on MacOS and configured git like so `git config --global core.crlf input`,
which means that when I commit text files to the repository git converts `CR+LF` into `LF`.
It however does not do this conversion the other way around (ie. when I check out files from the repository).

However in this case I try to stage (ie. add to the index) a file with `CR+LF` that comes from Windows.

### Convert CR+LF into LF

Convert `CR/LF` into `LF` in the file `file_with_crlf.txt` before adding it to the index.

```Shell
dos2unix -k file_with_crlf.txt

git add file_with_crlf.txt       # No fatal error this time
```

where `-k` asks _dos2unix_ to keep the file dates unchanged

core.autocrlf
--------------

- On *Windows*: `git config --global core.autocrlf true`
- On *Linux*: `git config core.autocrlf input`

[Why?](https://stackoverflow.com/q/3206843/386517)

What the character set encoding of a file?
------------------------------------------

```Shell
file -i  my_file
```

