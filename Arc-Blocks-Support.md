Wiki dedicated for knows issues and FAQs for Arc Blocks

### TypeError: Cannot destructure property 'ext' of 'undefined' or 'null'.

This issue is most likely related to the editor not being able to find the default output type.
Make sure:
* Your `FUSION_RELEASE` is up to date or a supported version. Check currently supported versions [here](https://github.com/WPMedia/fusion/blob/gh-pages/production.json).
* You have waited a couple of minutes until webpack is done watching files. Sometimes webpack takes a couple of minutes until all children are properly loaded.
* You have a default output type in your repo or you're using the `default-output-block`