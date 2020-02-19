
Aliases Alias
-------------

The below aliases may come in handy if you intend to use the above commands on a regular basis or need an easier way to remember them without the syntax burden.

```
git config --global alias.hide       'update-index --assume-unchanged`
git config --global alias.unhide     'update-index --no-assume-unchanged`
git config --global alias.unhide-all 'update-index --really-refresh'
git config --global alias.hidden     '!git ls-files -v | grep '^[a-z]' | cut -c3-'
```
