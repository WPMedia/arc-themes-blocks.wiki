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

Files can be excluded using `.npmignore` and included using `files` in the package.json. I excluded, for example, some arc content sources that were previously not even resolving after the change. 

After this reduced package size, visible by downloading the package then running `du -sh` on the package or `ls` on the folder, I was still seeing the silent failure of deploying. 

This led to making shared blocks and dependencies installed at a top-level `peerDependencies` (assumed to be installed) rather than `dependencies` (installed on `npm i`). 

