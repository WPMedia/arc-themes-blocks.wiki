## Base Knowledge With Deployments

To start, you may be familiar with the deployments page: https://redirector.arcpublishing.com/deployments/fusion/. From this view, you can see multiple bundles. You should have your previous stable deployments here. 

> If this is not available, see below for options `Specify block version`

## Report The Bug 

If you experience issues, report them to representatives at Arc. I like to write bug reports as follows:  

```
When I am on page X, and when I click the start button, 

I'm expecting the button to turn green.

What actually happens is that the start button turns red.
```

As much detail about page url and specific buttons will make the issue resolved faster and more thoroughly in the future with the `when ...` part. Formatting the report with `I'm expecting ...` and `what actually happens ...` allows a developer to understand the target behavior versus what's happening. 

## How To Use A Previous Deployment 

Within the page, you will see multiple bundles running. The goal will be to find the most recently deployed and working bundle. Once you find that bundle, click the three dots button on the far right of the bundle. Then click `Promote`. This will use the previous versions of the package when that bundle was built. This is the most thorough and safe way of restoring your app to its previous state. 

If you redeploy a bundle from below the existing uploaded bundles, the problematic packages will be used. 

## Specify blocks version basic understanding

One of the fundamental goals of the themes blocks is having all of the blocks versioned together. This ensures that blocks work with compatible versions of each other. (Read more about [monorepos](https://www.perforce.com/blog/vcs/what-monorepo#:~:text=A%20monorepo%20(mono%20repository)%20is,it%20easier%20to%20refactor%20code) or [semantic versioning](https://semver.org/).) In line with this goal, you can specify the version or tag in the `environment/index.json` for all blocks. 

```json
{
  "BLOCK_DIST_TAG": "stable"

}
```

As you can see, a [dist tag](https://docs.npmjs.com/cli/dist-tag#purpose) `stable` is used in this example. They are an alias for a version number that will be set by themes block developers for your organization's purpose. For example, if you're showing the blocks to actual readers in a production environment, you would use the `stable` tag. But, if you're working on custom blocks development, or testing a release ahead of time, you might want to use `canary`, `beta` or `hotfix`, depending on your requirements. Please talk with a technical manager if you're unsure about what distribution tag to test with or if you're unfamiliar with editing [`.json`](https://www.w3schools.com/js/js_json_syntax.asp) files. 

## If You Experience issues and want to specify block version 

Please talk with a technical manager to determine a safe previous version of blocks to use and the syntax to use. In the case of a production issue or issue with a dist tag, you may want to specify the actual major (e.g., `~5`) or major and minor (e.g., `~5.2`) version number rather than its dist tag alias (e.g., `stable`). If you're a developer and familiar with this process, you can look at history of blocks and dist tags using the command `npm view @wpmedia/share-bar-block@latest versions` to see previous aliases for the dist tag that you may have been using. 

Thus, you can edit `environment/index.json` if your technical manager describes a version to use accordingly:

```json
{
  "BLOCK_DIST_TAG": "~5"

}
```