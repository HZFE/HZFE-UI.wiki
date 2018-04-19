1. Check `.commitlintrc.js` before committing.

    As our `preset` in `conventional-changelog` is `angular`, commits match the following type: `feat`, `fix` or `perf` will appear in the changelog. However if there is any BREAKING CHANGE, the commit will always appear in the changelog.

2. Update the version by `npm version <patch, minor, major> -m "upgrage message"`

    ```
    patch + 0.0.1
    minor + 0.1.0
    major + 1.0.0
    ```

    Tips: Check `scripts` in package.json, we add these scripts: `preversion` `version` and `postversion`. So after commit something, when we run `npm version patch -m "test"`, it invoke `preversion` => bump the version as required => `version` => `postversion`.

    Want more details, check [here](https://docs.npmjs.com/misc/scripts) and [here](https://docs.npmjs.com/cli/version).