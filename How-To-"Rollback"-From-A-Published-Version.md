# How To "Rollback" From A Published Version

Since all blocks are now versioned together (see [github actions](https://github.com/WPMedia/fusion-news-theme-blocks/actions)), if there's a version of blocks that is broken, they all will need to be updated. 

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

2. Then, when you identified the version working (or at least not breaking the undesired way), you can get back to that commit before the version changed. Here's basic [instructions](https://stackoverflow.com/a/28932585) for reverting to a commit. 

```
git reset --hard <commit id right before merge>
git push origin <current branch> -f
```

3. Next, you want to publish forward. It's not good practice (and often impossible) to remove or terminate a package version. It is good practice to deprecate that version (will get to later). Once you've reset and pushed your branch to its desired state, you can publish a new version from that previous HEAD. (See How To Publish for more info.)

```


```



 




```