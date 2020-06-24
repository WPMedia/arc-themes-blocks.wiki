## Base Knowledge With Deployments

To start, you may be familiar with the deployments page: https://redirector.arcpublishing.com/deployments/fusion/. From this view, you can see multiple bundles. You should have your previous stable deployments here. 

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







