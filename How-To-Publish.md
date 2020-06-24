
---
NOTE: Any time before publishing, make sure you've removed nested node modules and installed updated top-level dependencies. This will ensure there's no halfway publish if the tags for publishing are pushed but the packages are not actually published. This is a known bug in lerna.

`rm -rf node_modules/`

`npm i`

`npx lerna clean`

If this does happen, you can use `from-package` syntax in lerna [docs](https://github.com/lerna/lerna/tree/master/commands/publish#bump-from-package). Everything will be alright.

To doublecheck yourself, please use `npm view [package name]` or `npm view [package name]@[desired tag]` to view your work. 

---

1. Pull the latest `staging` branch. 

`git checkout staging`

`git fetch -a`

2. Branch off the `staging` branch

`git checkout -b PEN-[jira ticket num]-[brief description of feature]`

3. Do the work (heh). Commit as you go, which will run the linter and tests.

4. Make pull request using github against the `staging` branch. Get approval for your pr on your feature branch. 

5. Merge into `staging` branch. Pre-publish your changed packages. Select either `prepatch`, `preminor` or `premajor` for each of your blocks in lerna cli options. ([See semantic versioning cheatsheet](https://devhints.io/semver) for reference versioning.) If there's a block that you have not changed, reach out to team-members.

`npx lerna publish --preid beta --pre-dist-tag beta`

6. Go to new theme feature pack's `blocks.json`. Change your blocks to the @beta release in the blocks list (eg, "@wpmedia/header-nav" -> "@wpmedia/header-nav@beta"). Make a pr against the news theme repo making that change to the `master` branch. Then publish that change using deployment strategy to the staging environment. Alert quality assurance stakeholder that the change has been published.

7. After either design qa or qa approval, make a pull request from the staging branch to the master branch. (Should we make a new pr for just your staging changes?) 

8. Once the pr has been approved, merge your feature staging branch to master. Then, in master, you can publish against what's changed. (This could be done at the end of a sprint.) From the master branch, check what's changed from lerna's perspective. This is mostly a sanity check that it should be only your changes (assuming last person to merge followed these steps)

`npx lerna publish --conventional-commits --conventional-graduate`

9. After publishing from the `master` branch, rebase `staging` on top of `master` so that the two branches are the same and so that we can start the block development cycle over again.

```sh
# Ensure we're on the master branch
git checkout master
# Ensure we have the latest from master
git pull origin master
# Checkout staging
git checkout staging
# Ensure we have the latest from staging
git pull origin staging
# Rebase staging onto master
git rebase master
# Push the updated staging branch (--force is required or else it will fail)
git push --force origin staging
```
