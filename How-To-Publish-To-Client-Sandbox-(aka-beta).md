In order to publish to the `beta` tag, you need to merge into the `beta` branch. You can make a pull request from `canary` to `beta` branches to do so. Get one approval from someone else on the team to check your work.

If all the tickets required to publish are in `canary` branch, and you want to test as a release candidate before, then: 

- merge `canary` into `rc`
- this allows blocks developers to continue iterating on the canary branch

## More Info On Rebasing 

## Cut The `canary` development process for RC release 

1. Ensure all tickets are in current canary branch ready. 
2. `git push origin canary:rc`
3. This will publish that version with the rc tag for testing. 
4. Ensure the engine theme sdk and news-theme-css have also been published to the `rc` tag. (For the news-theme-css, that process is done locally. Engine theme sdk can be done by merging into rc branch.)
5. Go to admin in Okta
6. Go to themes internal site. Find the dev-sandbox environment. Then, in the deployer, deploy a feature pack that has the rc versions of the aforementioned repos. This can be done in the `environment/` folder using BLOCK_DIST_TAG (note: not the `.env` file).
7. Make sure that version is designated as the version release. 
8. After it's approved, merge `rc` tag into `beta` branch. 
9. Then, make sure that `beta` branch is rebased onto canary `branch`.