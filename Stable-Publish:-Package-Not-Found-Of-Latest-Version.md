1. Re-run github action. It's possible that the publish to Github Packages didn't happen as fast as the github action lol.
2. Republish locally


`npx lerna publish --force-publish` locally. if you have to, make an empty commit to make lerna think it's changed.

This may have happened because the conventional graduate did not apply to the package changed. you can verify this by looking at the package's package.json to validate that there's been no change.

examples

of 1: https://github.com/WPMedia/fusion-news-theme-blocks/actions/runs/486015862

after re-running https://github.com/WPMedia/fusion-news-theme-blocks/actions/runs/486015863

of 2: https://github.com/WPMedia/fusion-news-theme-blocks/actions/runs/485944653