## Update CHANGELOG.md

- Execute `changelogger release v<version>`

## Build PHAR

- Bump version number in `config/app.php` and `package.json`
- Execute `changelogger app:build` and commit PHAR file
- Rename PHAR to `changelogger-0.2.0.phar`. This file will be uploaded to the [GitHub release](https://github.com/churchtools/changelogger/releases) later on
- Sign PHAR with `gpg -ab builds/changelogger-<version>.phar`
- Upload PHAR and ASC to [GitHub release](https://github.com/churchtools/changelogger/releases)

