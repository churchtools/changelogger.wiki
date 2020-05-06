## Update Website

- Copy updated `CHANGELOG.md` to `docs/changelog.md` (keep frontmatter)
- Build & deploy new site: `./deploy.sh`

## Build PHAR

- Bump version number in `config/app.php`
- Execute `changelogger app:build` and commit PHAR file
- Execute `changelogger release v<version>` and commit `CHANGELOG.md`
- Bump Version and create git tag

- Rename PHAR to `changelogger-0.2.0.phar`. This file will be uploaded to the [GitHub release](https://github.com/churchtools/changelogger/releases) later on
- Sign PHAR with `gpg -ab builds/changelogger-<version>.phar`
- Upload PHAR and ASC to [GitHub release](https://github.com/churchtools/changelogger/releases)