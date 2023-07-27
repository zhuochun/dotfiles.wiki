Clone faster:

```
# no tags
git clone --no-tags git@...

# shallow clone
git clone --depth 1 --no-tags git@...

# no blob
git clone --filter=blob:none --no-tags git@...
```