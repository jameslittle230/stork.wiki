## Prepare
1. Bump the version in package.json and Cargo.toml
1. Commit the version bump to master and push
1. Make sure `master` passes
1. Prepare documentation and stats on stork-site
    * `python3 scripts/generate_stats.py`
1. Write a changelog

## Release
1. Check out the commit you want to build (usually the latest master, but sometimes not)
1. Run `$ git tag -a vX.Y.Z -m "Release version X.Y.Z"`
1. Run `$ git push origin vX.Y.Z`
1. Wait for the release to be built

## Aftercare
1. Check that the demo on https://stork-search.net still works. If so:
1. Add the changelog to the release, and publish the release
1. Push the new content to [stork-site](https://github.com/stork-search/site)
1. Generate a new brewfile based on the Github-generated tarball: 
    * `$ rm /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core/Formula/stork.rb`
    * `$ brew create https://github.com/jameslittle230/stork/archive/vX.Y.Z.tar.gz`
1. Manually update the URL and SHA in the [Homebrew formula file](https://github.com/jameslittle230/homebrew-stork-tap/blob/master/Formula/stork.rb)
1. Run `$ cargo publish`
1. Download the build artifacts from Github and upload them to S3
