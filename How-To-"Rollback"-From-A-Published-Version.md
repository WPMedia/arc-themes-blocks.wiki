Since all blocks are now versioned together (see [github actions](https://github.com/WPMedia/fusion-news-theme-blocks/actions)), if there's a version of blocks that is broken, they all will need to be updated.

**NOTE:** Not all reverts will be the same, different issues can and will demand different solutions. Consult repo maintainers with any question and be sure to clarify any uncertainties when they come up.

1. Find which versions or tags (like `latest`, `canary`) is broken. Then find when that wasn't happening. For example ...

```
# upgraded to stable and that broke
$ npm view @wpmedia/share-bar-block@stable version
5.1.0

# you would look back at to the last version if that was working
$ npm view @wpmedia/share-bar-block@stable versions
[
   ...
  '5.0.2-beta.0',
  '5.0.11',
  '5.1.0-beta.0',
  '5.1.0' 
]
```

2. Then, when you identified the version working (or at least not breaking the undesired way), you can get back to that commit before the version changed. Here's basic [instructions](https://stackoverflow.com/a/28932585) for resetting to a commit. You should still have your new code in your `staging` branch to work on in the future. (See note below `Alternative For Reverting*` for alternate way that reverts rather than reset.)

```
git reset --hard <commit id right before merge>
git push origin <current branch> -f
```

3. Next, you want to publish forward. It's not good practice (and often impossible) to remove or terminate a package version. It is good practice to deprecate that version (will get to later). Once you've reset and pushed your branch to its desired state, you can publish a new version from that previous HEAD. (See [How To Publish](https://github.com/WPMedia/fusion-news-theme-blocks/wiki/How-To-Publish) for more info.)

```
# create a new version 
# explicitly publish packages tagged in the current commit with `from-git`
# target tag ensures it's publishing to branch's existing tag (if master, then latest or stable)

npx lerna publish from-git --dist-tag <target tag, likely `stable`>

# if the version already exists 
# will need to iterate forward, past previous version
# if the last version was major, it'd need to go past that wrong transition (4.8 -> 5.0) with custom version (4.8 -> 5.1)

npx lerna version
# then pick 5.1 or whatever version is past problematic one 

npx lerna publish from-git --dist-tag <target tag, likely `stable`>
```

4. Once that is published, you can [deprecate](https://docs.npmjs.com/cli/deprecate) the problematic version (5.0) so that using it generates a warning in the command line. Like I said, you shouldn't terminate the release.

```
npm deprecate <pkg>[@<version>] <message>
npm deprecate @wpmedia/share-bar-block@5.0 Something got messed up with the facebook link

```

5. You can validate the publish by looking at one or two packages. 

```
npm view @wpmedia/share-bar-block@stable version
5.1
# it should show the version you've just published 
```

6. The bundle should then be redeployed to catch the new issue. 

7. Moving forward, the `staging` branch should have the code you've just reset. You can work on a fix there. Then follow the same process for [publishing](https://github.com/WPMedia/fusion-news-theme-blocks/wiki/How-To-Publish) in the future moving forward. 



## Alternative For Forward Reverting*

If it's a really small change, it'd likely be easier to [revert](https://schacon.github.io/git/git-revert.html) moving forward. 

2. When you find the commit that you want to revert to, you find the commit hash either through `git log` or GitHub commit list. Then I'd recommend this with the `0766c053` being an ok shortening of whatever long commit hash `0766c05389573j4h`. Good explanation from [stack](https://stackoverflow.com/a/21718540)

```
git revert --no-commit 0766c053..HEAD
git commit
git push
```

Go back to step 3 above. It will likely be easier for you to move forward rather than moving back by reverting the commit explicitly rather than resetting to an older state for lerna to notice that your githead has changed and you're moving forward. Also, it prevents you from potentially losing code. It will look like this for [example](https://github.com/WPMedia/news-theme-css/commit/c2d0f8c25946bd347f94ff61172c81d94bab0df1).

```
commit c2d0f8c25946bd347f94ff61172c81d94bab0df1
Author: jackhowa <jack.howard@washpost.com>
Date:   Tue Jun 2 11:09:55 2020 -0500

    Revert "Remove the duplicated CSS properties and apply more generic to the col class"
    
    This reverts commit 40fdee18f5e7deb58a97daaa944325cd1d9d630d.

commit 28b4c3934781e8ab216a0492f780dc13333995dc
Author: Brent Miller <brent.miller@washpost.com>
Date:   Mon Jun 1 14:22:22 2020 -0500

    2.1.7

commit e6ed6dd2fdb04853e48597e822f8d66a1782c9c0
Author: Brent Miller <brent.miller@washpost.com>
Date:   Mon Jun 1 14:21:34 2020 -0500

    added util class for internal rows to reduce grid-column-gap

commit 03594ea229aab1fbe2c5a1c4bb25a4a964f646df
Merge: 1807cee 40fdee1
Author: Brent Miller <visionbegin@gmail.com>
Date:   Mon Apr 27 09:50:01 2020 -0500

    Merge pull request #10 from WPMedia/remove-grid-duplicate-code
    
    Remove the duplicated CSS properties and apply more generic to the col class

commit 40fdee18f5e7deb58a97daaa944325cd1d9d630d
Author: Matthew Roach <matthew.roach@washpost.com>
Date:   Mon Apr 27 15:41:30 2020 +0100

    Remove the duplicated CSS properties and apply more generic to the col class

commit 1807cee131997daf7eec2c148474bb0b61ebde42
Author: Brent Miller <brent.miller@washpost.com>
Date:   Mon Apr 27 09:27:04 2020 -0500

    2.1.6

```

