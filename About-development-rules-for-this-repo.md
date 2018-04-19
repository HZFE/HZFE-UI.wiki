1. Check `.commitlintrc.js` before committing.

    As our `preset` in `conventional-changelog` is `angular`, commits match the following type: `feat`, `fix` or `perf` will appear in the changelog. However if there is any BREAKING CHANGE, the commit will always appear in the changelog.

2. Update the version by `npm version <patch, minor, major> -m "upgrage message"`
    ```
    patch + 0.0.1
    minor + 0.1.0
    major + 1.0.0
    ```
    Want more details, check [here](https://github.com/conventional-changelog/conventional-changelog/blob/master/packages/conventional-recommended-bump/index.js).