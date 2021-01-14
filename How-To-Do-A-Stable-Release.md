# Blocks 

Merge `beta` branch into `stable` branch. 

Then, locally, we need to iterate the lerna version. Then push. 

This will publish to `latest` tag.

```
npx lerna publish --conventional-commits --conventional-graduate
```

`--dry-run` to test

https://github.com/WPMedia/fusion-news-theme-blocks/blob/stable/News%20Theme%20Development.md#for-stable-releases-it-remains-manual-process
