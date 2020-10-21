Wiki dedicated for knows issues and FAQs for Arc Blocks.

### TypeError: Cannot destructure property 'ext' of 'undefined' or 'null'.

This issue is most likely related to the editor not being able to find the default output type.
Make sure:
* Your `FUSION_RELEASE` is up to date or a supported version. Check currently supported versions [here](https://github.com/WPMedia/fusion/blob/gh-pages/production.json) or check the **#arc-blocks** channel description to get the most updated themes development version.
* You have waited a couple of minutes until webpack is done watching files. Sometimes webpack takes a couple of minutes until all children are properly loaded.
* You have a default output type in your repo or you're using the `default-output-block`.

### Images are broken or not loading properly
This is most likely an image resizer issue. Make sure you have a `resizerKey` in your `.env`. The resizer's resizer url is based upon site properties.

### How do I specify a block or framework version?
To specify a block version for all your blocks to use you can use the environment variable `BLOCK_DIST_TAG`, and to specify a news-theme-css or engine-theme-sdk version for your arc blocks to use you can use the environment variables `CSS_DIST_TAG` and `ENGINE_SDK_DIST_TAG`.

### Fusion is not installing a specific block version
If you are using a version other than `@canary`, `@beta`, `@stable` or `@latest` (e.g. `@foo` or `@2.2.2`) , Fusion will override your version with either your `BLOCK_DIST_TAG` version or `@stable` as a fallback. The same applies to _engine-theme-sdk_ and _news-theme-css_.

### How can I configure the language of a block?
You can define translated items in the block's `intl.json` file. [Here is an example](https://github.com/WPMedia/fusion-news-theme-blocks/blob/canary/blocks/byline-block/intl.json) in Swedish and Norwegian for the byline block.

### Is there a way to include an external link in the footer block?
If you add a `Link` in site service hierarchy, you can configure it to point to an external URL.

### How do `package-lock.json` really work for blocks?

In practice, the package-lock does not affect the blocks as they’re currently setup for better and for worse. I’d recommend only affecting the block that you’re working on. Running `npx lerna bootstrap` will change the package-lock for potentially all blocks. If you run `npm i` at the root of your repo, you should get all of the dependencies you need for local development. 

### If you see issue about docker-compose.yml not found and, in the callstack, see something about .npmrc. 

Look to ensure they have .npmrc file in blocks and feature pack repo.