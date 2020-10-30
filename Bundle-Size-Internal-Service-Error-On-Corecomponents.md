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

Performance investigation for reports: 

```
fields @timestamp, @message
| filter @type="REPORT"
| sort @timestamp desc
| limit 2000
```

kind of hard to say lambda stats because it seems to fail before: 

```
2020-10-16T16:02:16.438-05:00
REPORT RequestId: 70d1cfd7-b6fd-47cc-95d8-723aaf45dcb8 Duration: 62107.04 ms Billed Duration: 62200 ms Memory Size: 3008 MB Max Memory Used: 1197 MB
967
2020-10-16T16:02:16.437-05:00
2020-10-16T21:02:16.437Z 70d1cfd7-b6fd-47cc-95d8-723aaf45dcb8 ERROR Error: "npm" exited with code: 1 at ChildProcess.proc.on (/var/task/compiler/src/utils/promises.js:19:37) at ChildProcess.emit (events.js:198:13) at ChildProcess.EventEmitter.emit (domain.js:448:20) at maybeClose (internal/child_process.js:982:16) at Process.ChildProcess._handle.onexit (internal/child_process.js:259:5) at Process.onexit (/var/task/compiler/node_modules/async-listener/glue.js:188:31)
968
2020-10-16T16:02:16.437-05:00
2020-10-16T21:02:16.437Z 70d1cfd7-b6fd-47cc-95d8-723aaf45dcb8 ERROR Invoke Error {"errorType":"Error","errorMessage":"\"npm\" exited with code: 1","stack":["Error: \"npm\" exited with code: 1"," at ChildProcess.proc.on (/var/task/compiler/src/utils/promises.js:19:37)"," at ChildProcess.emit (events.js:198:13)"," at ChildProcess.EventEmitter.emit (domain.js:448:20)"," at maybeClose (internal/child_process.js:982:16)"," at Process.ChildProcess._handle.onexit (internal/child_process.js:259:5)"," at Process.onexit (/var/task/compiler/node_modules/async-listener/glue.js:188:31)"]}
969
2020-10-16T16:02:12.885-05:00
npm ERR! fusion-engine@ build:prod: `npm run build-only:prod`
970
2020-10-16T16:02:12.885-05:00
npm ERR! Exit status 1
971
2020-10-16T16:02:12.885-05:00
npm ERR!
972
2020-10-16T16:02:12.885-05:00
npm ERR! Failed at the fusion-engine@ build:prod script.
973
2020-10-16T16:02:12.885-05:00
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.
974
2020-10-16T16:02:12.883-05:00
npm ERR! code ELIFECYCLE
975
2020-10-16T16:02:12.883-05:00
npm ERR! errno 1
976
2020-10-16T16:02:12.876-05:00
npm ERR! fusion-engine@ build-only:prod: `NODE_ENV=production node ./webpack/prod.js`
977
2020-10-16T16:02:12.876-05:00
npm ERR! Exit status 1
978
2020-10-16T16:02:12.876-05:00
npm ERR!
979
2020-10-16T16:02:12.876-05:00
npm ERR! Failed at the fusion-engine@ build-only:prod script.
980
2020-10-16T16:02:12.876-05:00
npm ERR! This is probably not a problem with npm. There is likely additional logging output above.
981
2020-10-16T16:02:12.874-05:00
npm ERR! code ELIFECYCLE
982
2020-10-16T16:02:12.874-05:00
npm ERR! errno 1
983
2020-10-16T16:02:12.869-05:00
at Object.Module._extensions..js (internal/modules/cjs/loader.js:789:10)
984
2020-10-16T16:02:12.869-05:00
at Module.load (internal/modules/cjs/loader.js:653:32)

```

success logs 

```
2020-10-19T09:17:24.315-05:00
REPORT RequestId: f083e1f2-96d3-4f5b-9e13-d52bdd2f8b1d Duration: 143310.51 ms Billed Duration: 143400 ms Memory Size: 3008 MB Max Memory Used: 1256 MB Init Duration: 682.13 ms
3
2020-10-19T09:17:23.929-05:00
2020-10-19T14:17:23.929Z fusion:compiler:upload uploaded: /tmp/tmp.ESjoUX1J2u
```

- I've enabled additional logging functionality in the sandbox environment. Will continue monitoring that


# Work Completed 

- See pr for npmignore example contrasting with files in package.json -> files: https://github.com/WPMedia/fusion-news-theme-blocks/pull/520


# Next 

- 2.6.2, 2.6.3 succeeds on deploy without deploy (beta) 
- 2.6.5-rc.0 hit size limit with the same bundle (beta)