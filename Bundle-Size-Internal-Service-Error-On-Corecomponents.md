## Summary 

On Friday, Oct 16, around noon, there were 'Internal Service' errors shown on deployed bundles. This was discovered by previewing a bundle. There was no error shown with deploying the bundle on the UI. The error in the console was related to configs not found. 

## Investigation 

After looking at the compiler cloudwatch `/aws/lambda/fusion-compiler-corecomponents` logs, I saw repeated error: 

`npm WARN tar ENOSPC: no space left on device, write`

You can see the error by making sure you have a high limit on the query: 

```
fields @timestamp, @message
| sort @timestamp desc
| limit 2000
```

After removing some mock files included in the blocks, there was some size relief found in S3 `arc-fusion-discrete-us-east-1/environments/corecomponents/deployments` block number visible in deployer. You will notice that there is a cap. 

Files can be excluded using `.npmignore` and included using `files` in the package.json. I excluded, for example, some arc content sources that were previously not even resolving after the change. See commits https://github.com/WPMedia/fusion-news-theme-blocks/commit/0368a1d40bd8e7ac176a360ca941c580d36fa6a0 https://github.com/WPMedia/fusion-news-theme-blocks/commit/dfeec58f65346df7fb6595038b7fe418cabda333 https://github.com/WPMedia/fusion-news-theme-blocks/commit/cb4e0f003e2222b01cfbf6568bb2ff0b6fc7f275

After this reduced package size, visible by downloading the package then running `du -sh` on the package or `ls` on the folder, I was still seeing the silent failure of deploying. 

This led to making shared blocks and dependencies installed at a top-level `peerDependencies` (assumed to be installed) rather than `dependencies` (installed on `npm i`). (See [pr](https://github.com/WPMedia/fusion-news-theme-blocks/pull/506).)

After some fiddling, the correct dependencies were left in, including `use-debounce`. Unique dependencies to a block not included in the fusion-news-theme's package.json will only be installed if they are dependencies not peerDependencies.

The s3 sizes of the arc-fusion-discrete-us-east-1/environments/corecomponents/deployments with the number can be found. This will show if the deployment was successful.

## Next Steps 

- [ ] Document using peerDependencies. When to use, when not to. Can we make further improvements in blocks installer?
- [ ] Create .npmignore in each block. I tried with  ` find . -0 -type d -exec touch {}/.npmginore \;\n` (got pretty close)
-> make each block ignore *.test.js and *.test.jsx and any other extraneous deps 

## Related `/tmp` limit info

```
/tmp directory storage

512 MB
```

https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html 

Peformance investigation for reports correlated with no space error: 

```
fields @timestamp, @message
| filter @message like 'REPORT' or  @message like 'no space'
| sort @timestamp desc
| limit 2000
```