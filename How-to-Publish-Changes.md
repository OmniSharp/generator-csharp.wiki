You can use the instructions below to publish the npm package to [npmjs.org](https://www.npmjs.com/package/generator-aspnet).

1. Get latest from git and switch to the ```master``` branch
1. Update version in ```packages.json``` using the ```npm version``` tool (_sample command ```npm version 1.0.0``` where ```1.0.0``` is the new version_)
1. Run ```npm test``` to ensure all tests pass locally
1. Check in changes in the ```master``` branch
1. Push changes to github
1. Ensure that the [Travis CI](https://travis-ci.org/OmniSharp/generator-csharp) build is passing
1. Merge changes from ```master``` to ```release``` branch
1. Push changes to github in the ```release``` branch

The [Travis CI](https://travis-ci.org/OmniSharp/generator-csharp) is configured to automatically publish to [npmjs.org](https://travis-ci.org/OmniSharp/generator-csharp) whenever a change is pushed to ```release``` because of this the version must always be updated in one of the commits in the CI build.