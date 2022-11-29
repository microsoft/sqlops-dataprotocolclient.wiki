# Creating a new release

1. Confirm that all your changes have been reviewed and merged to `main`
2. Checkout the release branch and pull your changes
``` bash
git checkout release
git pull origin main
```
3. Increment the version number in `package.json`
4. Build the release branch
``` bash
cd sqlops-dataprotocolclient
yarn
yarn run watch
```
5. Confirm that `git status` shows only changed lib files and your modified `package.json`
6. Commit and push changes to release branch
7. On github, under [releases](https://github.com/Microsoft/sqlops-dataprotocolclient/releases), create a new release with the tag showing your new version number, and the target as `release`


### Using this package

This package is currently not published to a package repository such as NPM. To reference this package add the following entry into 

```json
"sqlops-dataprotocolclient": "github:Microsoft/sqlops-dataprotocolclient#<VERSION>",
```

where `<VERSION>` is the version number from the release you want to use (e.g. `github:Microsoft/sqlops-dataprotocolclient#1.3.1`)