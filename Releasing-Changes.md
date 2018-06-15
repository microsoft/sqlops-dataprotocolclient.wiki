# Creating a new release

1. Confirm that all your changes have been reviewed and merged to `master`
2. Checkout the release branch and pull your changes
``` bash
git checkout release
git pull origin master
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


### Utilizing a new release in SQL Ops Studio
To use the newest release in SQL Ops Studio update the version number for dataprotocolclient in `sqlopsstudio\extensions\mssql\package.json`. Use `yarn` and `yarn run watch` to download and use the newest release.

