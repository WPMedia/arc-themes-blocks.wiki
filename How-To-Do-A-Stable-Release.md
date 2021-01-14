# Blocks 

Merge `beta` branch into `stable` branch. 

Then, locally, we need to iterate the lerna version. Then push. 

This will publish to `latest` tag. The GitHub Action on push will publish to `stable` tag. 



```
npx lerna publish --conventional-commits --conventional-graduate
```

`--no-push` to test

The `lerna.json` file version will iterate

https://github.com/WPMedia/fusion-news-theme-blocks/blob/stable/News%20Theme%20Development.md#for-stable-releases-it-remains-manual-process

See GitHub Action for pushing to latest: https://github.com/WPMedia/fusion-news-theme-blocks/actions?query=workflow%3A%22latest+and+stable+dist-tag+parity%22

# News-Theme-CSS

Publishes manually 

`npm run build-all`

`npm version minor`
Publish to the beta dist-tag npm publish --tag beta

`npm publish`

Add that tag as stable 
`npm dist-tag add @wpmedia/news-theme-css@<version> stable`

# Engine Theme SDK

- Merge into the stable branch
https://github.com/WPMedia/engine-theme-sdk/actions?query=workflow%3A%22Stable+build%22
