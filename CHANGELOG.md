# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [4.7.12] - 2026-12-19

### Fixes
- The plugin tarballs (`secrets`, `secrets-getter`, `secrets-post-renderer`) no longer contain a truncated copy of themselves. ([#957](https://github.com/jkroepke/helm-secrets/issues/957))

## [4.7.11] - 2026-11-12

### Security
- Secret backend names given via the `backend!` prefix of value files, URLs or literals could escape the built-in backend directory with `../` and run files from the rendered repository, bypassing the 4.7.10 restriction. Only `noop`, `sops` and `vals` are now treated as built-in backends. ([GHSA-8r99-ccp5-4hrf](https://github.com/jkroepke/helm-secrets/security/advisories/GHSA-8r99-ccp5-4hrf))

## [4.7.10] - 2026-10-25

### Security
- Out-of-tree secret backends (file paths) are no longer loaded via the `backend!` prefix of value files, URLs or literals unless they are listed in `HELM_SECRETS_ALLOWED_BACKENDS`. `--backend` and `HELM_SECRETS_BACKEND` are not affected. ([#916](https://github.com/jkroepke/helm-secrets/pull/916))

### Fixes
- fix: comma-separated `-f`, `--values` and `--set-file` lists were not split on macOS (BSD sed) ([#915](https://github.com/jkroepke/helm-secrets/pull/915))
- fix: a `?` prefix on one value file no longer ignores missing files for all following `-f`, `--values` and `--set-file` arguments ([#914](https://github.com/jkroepke/helm-secrets/pull/914))
- fix: show backend errors from `--evaluate-templates` on Helm 4, which discards the stderr of post-renderer plugins ([#901](https://github.com/jkroepke/helm-secrets/issues/901))

## [4.7.9] - 2026-10-07

### Fixes
- fix: reuse imported GPG keys in nested Helm secrets getters, including `/dev/stdin` and WSL interoperability ([#899](https://github.com/jkroepke/helm-secrets/pull/899), [#898](https://github.com/jkroepke/helm-secrets/issues/898))

## [4.7.8] - 2026-09-23

### Fixes
- fix: detect Helm versions without a `v` prefix ([#890](https://github.com/jkroepke/helm-secrets/issues/890))

## [4.7.7] - 2026-06-08

### Fixes
- fix: newline gets stripped if wrapper + secrets:// is used. ([#791](https://github.com/jkroepke/helm-secrets/pull/#791))
- fix: preserve trailing newlines in unchanged --set literals ([#788](https://github.com/jkroepke/helm-secrets/pull/#788))

## [4.7.6] - 2026-04-04

### Fixes
- fix: add `HELM_SECRETS_CMD_TRACE=0` opt-out to skip `@echo on` in `run.cmd` and prevent stdout corruption on Windows when `HELM_DEBUG=1` ([#705](https://github.com/jkroepke/helm-secrets/pull/#705))
- fix: helm secrets -v outputs --version option description in addition to version number ([#738](https://github.com/jkroepke/helm-secrets/pull/#738))

## [4.7.5] - 2026-01-09

### Fixes
- noop backend not support encrypted files ([#680](https://github.com/jkroepke/helm-secrets/pull/680))

## [4.7.4] - 2025-11-22

### Fixes
- Release CI workflow

## [4.7.3] - 2025-11-21

### Fixes
- Release CI workflow

## [4.7.2] - 2025-11-21

### Added
- Push Helm plugin to ghcr.io registry

## [4.7.1] - 2025-11-20

### Fixes
- Verification filename mismatch on installation.

## [4.7.0] - 2025-11-16

### Added
- Helm 4 support

## [4.6.11] - 2025-10-19

### Fixes
- fix: preserve semantically relevant trailing newlines in decrypted data

## [4.6.10] - 2025-09-07

### Fixes
- fix: command not found error, if HELM_DATA_HOME contains brackets. ([#588](https://github.com/jkroepke/helm-secrets/pull/588))

## [4.6.9] - 2025-09-01

### Changed
- All GitHub Releases since 4.6.9 are immutable.

## [4.6.8] - 2025-09-01

### Fixes
- Release 4.6.7 as 4.6.8 due issue with the GitHub immutable releases.

## [4.6.7] - 2025-08-30

### Fixes
- fix: Change WSL CI tests to use Ubuntu distro instead of Debian ([#569](https://github.com/jkroepke/helm-secrets/pull/569))
- fix: Add Linux and Darwin commands to plugin.yaml ([#574](https://github.com/jkroepke/helm-secrets/pull/574))

## [4.6.6] - 2025-08-28

### Fixes
- fix: Add default platformCommand in plugin.yaml when no os value matches ([#566](https://github.com/jkroepke/helm-secrets/pull/566))

## [4.6.5] - 2025-05-20

### Fixes
- fix: Unable to install since helm 3.18.0 ([#530](https://github.com/jkroepke/helm-secrets/pull/530))

## [4.6.4] - 2025-05-02

### Fixes
- fix: gets a unique decrypted filename based on both its directory path and basename ([#505](https://github.com/jkroepke/helm-secrets/pull/505))


## [4.6.3] - 2025-03-01

### Fixes
- helm_wrapper does not honor escaped commas in --set arguments

## [4.6.2] - 2024-10-13

### Fixes
- fix: examples in the help of encrypt/decrypt commands
- fix: remove dependency on `xargs`, since it's not available on OpenShift

## [4.6.1] - 2024-08-09

### Fixes
- fix: Helm Secrets does not support spaces in windows user name ([#467](https://github.com/jkroepke/helm-secrets/pull/467))

## [4.6.0] - 2024-03-11

### Added
- Added a new custom backend for the 1Password CLI, which is located at `examples/backends/onepassword.sh` ([#431](https://github.com/jkroepke/helm-secrets/pull/#431))

### Fixes
- fix: parsing of array values (https://github.com/jkroepke/helm-secrets/issues/418)

## [4.5.1] - 2023-09-23

### Added
- `secrets+*-import://` added syntax checks

### Fixed
- Multiline parameter values
- Change all mozilla/sops to getsops/mozilla (https://github.com/getsops/sops/issues/1246)

## [4.5.0] - 2023-08-14

### Added 
- Added `--decrypt-secrets-in-tmp-dir` to solve concurrency issues or if work disk is read-only

### Changes
- BREAKING: helm-secrets requires vals 0.26.2 or higher

### Fixed
- Avoid quoting issues with literals and `vals` backend
- Remove `helm secrets version` to avoid a conflict with `helm version`

## [4.4.2] - 2023-03-11

### Fixed
- Error on custom protocol value files which are not resolving into yaml files

## [4.4.1] - 2023-03-06

### Fixed
- Exclamation mark in --set argument result into to backend not found error
- `HELM_SECRETS_LOAD_GPG_KEYS` uses home dir instead tmp dir which results into errors on argocd-repo-server

## [4.4.0] - 2023-02-18
### Added
- Migrations for ArgoCD multi source application limitations

### Fixed
- Error `curl: option --netrc-file=/custom-tools/.netrc: is unknown`, if NETRC environment variable is defined

## [4.3.0] - 2023-02-18
### Added
- Support for evaluating secret references (`--evaluate-templates`; `vals` backend) in helm templates (requires helm 3.9.0; vals 0.20+)
- Override secret backend per value file
- Restrict secret backend, using `HELM_SECRETS_ALLOWED_BACKENDS` environment variable

### Fixed
- Performance issues with large value files (`vals` backend)
- Remote value file download fails when URL contains query strings

## [4.2.2] - 2022-11-20
### Fixed
- Performance issues with large value files

## [4.2.1] - 2022-11-14
### Fixed
- fixes detection of SOPS YAML files with Windows line-endings (CR LF)

## [4.2.0] - 2022-11-08
### Added
- `--ignore-missing-values` (`HELM_SECRETS_IGNORE_MISSING_VALUES`). This option allows ignoring errors related to file not found.
- if paths or value files beginning with a `?` in beginning, all file not found errors related to that specific value file are ignored.
- Support for shell installed via scoop

### Fixed
- Multiple values in a single --set option not correctly passed to helm
- `cat: can't open '/dev/stdin': No such file or directory` on Windows

## [4.1.1] - 2022-09-21
### Fixed
- Fix handing of special character `\` from literal `vals` values
- Remove escape character `\` from literal `vals` values, if value contains quotes.

## [4.1.0] - 2022-09-20
### Added
- Support for literal `vals` values like `--set`, `--set-string` and `--set-json`, e.g. 
  - `--set auth.rootPassword=ref+vault://secret/mysql#/rootPassword`
- Support for literal `vals` values through downloader syntax `secrets+literal://`, e.g. 
  - `--set-file secrets+literal://ref+vault://secret/mysql#/rootPassword`

## [4.0.0] - 2022-09-11
### Added
- Support for decrypting files defined via `--set-file`

### Changed
- **Breaking**: Rename `helm secrets dec` to `helm secrets decrypt`
- **Breaking**: Rename `helm secrets enc` to `helm secrets encrypt`
- **Breaking**: The `decrypt` and `encrypt` command write the results to stdout now. Both commands support `-i` flag to en/decrypt file in-line. 
- **Breaking**: Secret drivers are renamed to secret backends
  - This is **breaking** custom integrations. All shell functions contains the name `driver` are renamed to `backend`, e.g.: `driver_encrypt_file` -> `backend_encrypt_file`
  - The CLI Arguments `--driver`, `-d` and `--driver-args` has been renamed to `--backend`, `-b` and `--backend-args`
  - The environment variables `HELM_SECRETS_DRIVER` and `HELM_SECRETS_DRIVER_ARGS` has been renamed to `HELM_SECRETS_BACKEND` and `HELM_SECRETS_BACKEND_ARGS`

### Removed
- `HELM_SECRETS_DRIVER` environment variable. `HELM_SECRETS_BACKEND`is a drop-in replacement.
- `helm secret clean` command.
- `helm secret terraform` command. The `helm secret decrypt --terraform` command is a drop-in replacement.
- `helm secret view` command. The `helm secret decrypt` command is a drop-in replacement.
- `vault` driver. The `vals` driver supports vault as backend, too.
- `envsubst` driver. The `vals` driver supports envsubst as backend, too.
- `droppler` driver.
- `sops://` protocol handler
- `secret://` protocol handler
- Parameter `--output-decrypt-file-path` (`HELM_SECRETS_OUTPUT_DECRYPTED_FILE_PATH`) that outputs the path of decrypted files only.

## [3.15.0] - 2022-08-08
### Changed
- Prefer bash from `Git for Windows` over `WSL` shell to avoid WSL interop incompatibilities
- Deprecate `vault` driver. The `vals` driver supports vault as backend, too.
- Deprecate `envsubst` driver. The `vals` driver supports envsubst as backend, too.
- Deprecate `droppler` driver. 

### Fixed
- Error with --set arguments, if WSL backend is used. 

## [3.14.1] - 2022-07-27
### Changed
- Handing of /tmp file in Windows environments. Fixes performance issues in native WSL environments

### Fixed
- Win32 Console error, if gpg.exe does not exists
- Debug output, if `helm --debug` is set.

## [3.14.0] - 2022-06-06
### Added
- Added error handling in case `curl` or `wget` is not installed.
- Added vals support on Windows
- Enable protocol handling on Windows. Requires the command `helm secrets patch windows` once.

### Changed
- Check detection of a sops encrypted files
- Prefer gpg4win, if available. Use `SOPS_GPG_EXEC=gpg` as environment variable to restore the old behavior.

### Fixed
- Error, if HELM_SECRETS_WINDOWS_SHELL contains spaces

## [3.13.0] - 2022-04-12
### Added
- Support for WSL on Windows

### Fixed
- Strip newlines on helm secrets terraform command

## [3.12.0] - 2022-02-03
### Added
- [Terraform Integration](https://github.com/jkroepke/helm-secrets/blob/5feb8cd38f6e89e680cab9c428d0a97e0143e703/examples/terraform/helm.tf). Can be used together with [external data source provider](https://registry.terraform.io/providers/hashicorp/external/latest/docs/data-sources/data_source)
- Enable parsing of [.netrc](https://everything.curl.dev/usingcurl/netrc) for http based values. The location of the .netrc can be overridden by `NETRC` environment variable.
- Environment variable `HELM_SECRETS_VALUES_ALLOW_SYMLINKS` to allow or deny follow symlinks.
- Environment variable `HELM_SECRETS_VALUES_ALLOW_ABSOLUTE_PATH` to allow or deny absolute value file paths.
- Environment variable `HELM_SECRETS_VALUES_ALLOW_PATH_TRAVERSAL` to allow or deny `dot-dot-slash` values file paths.

## [3.11.0] - 2021-11-25
### Added
- Add environment variable expansion for value files like `secrets://https://${GITHUB_TOKEN}@raw.githubusercontent.com/org/repo/ref/pathtofile.yml`.
  This feature is disabled by default and can be enabled by set the env var `HELM_SECRETS_URL_VARIABLE_EXPANSION=true`

### Changed
- Add more strict behavior around the downloader syntax to avoid infinite loops

## [3.10.0] - 2021-11-05
### Added
- Add [age](https://github.com/getsops/sops#encrypting-using-age) support for downloader plugin syntax.

### Changed
- Improvements to the ArgoCD integration documentation.

## [3.9.1] - 2021-10-09
### Fixed
- Wrong format on CHANGELOG.md

## [3.9.0] - 2021-10-09
### Added
- A better ArgoCD Integration. helm-secrets can load now gpg keys for you by using the uri `secrets+gpg-import://path/key.asc?path/secrets.yaml` as value file.
  As alternative, you can use `secrets+gpg-import-kubernetes://` to import a gpg key from an existing kubernetes secret, but it requires the kubectl command.
  Checkout the [docs/ARGOCD.md](docs/ArgoCD%20Integration.md) for more information.
- [vals](https://github.com/variantdev/vals) driver. vals supporting Vault, AWS SSM, GCP, sops, terraform states or other files.

## [3.8.3] - 2021-08-06
### Changed
- Allow dot, asterisk and underscore for the vault path

## [3.8.2] - 2021-07-14
### Fixed
- Decrypt partially encrypted sops files correctly

## [3.8.1] - 2021-06-12
### Fixed
- OUTPUT_DECRYPTED_FILE_PATH: parameter not set

## [3.8.0] - 2021-06-12
### Added
- New parameter `--output-decrypt-file-path` (`HELM_SECRETS_OUTPUT_DECRYPTED_FILE_PATH`) that outputs the path of decrypted files only.
- `HELM_SECRETS_DEC_PREFIX` variable in addition to `HELM_SECRETS_DEC_SUFFIX`
- New parameter `--version`
- cygwin compatibility

### Changed
- `HELM_SECRETS_DEC_SUFFIX` has been changed from `.yaml.dec` to `.dec`. Additionally, while append the suffix, the file extension `.yaml` is not stripped anymore.
- The detection of encrypted sops files has been changed. Instead, looking for `sops:` and `version:`, the string `unencrypted_suffix` is used now.

## [3.7.0] - 2021-05-22
### Added
- envsubst driver

### Changed
- Output errors on stderr

## [3.6.1] - 2021-03-30
### Fixed
- `mktemp: too few X's in template` error on macOS if gnu coreutils preferred over builtin bsd tools.

## [3.6.0] - 2021-03-29
### Added
- Detect ArgoCD environment by `ARGOCD_APP_NAME` environment variable and set `HELM_SECRETS_QUIET=true` by default. ([#83](https://github.com/jkroepke/helm-secrets/pull/83))

### Removed
- **The default sops installation is removed, since helm-secrets could be used with hashicorp vault which does not require sops.**

### Fixed
- Cleanup all temporary files.

## [3.5.0] - 2021-02-20
### Added
- Added `--driver-args` to pass additional argument to underlying commands ([#82](https://github.com/jkroepke/helm-secrets/pull/82))

### Fixed
- "grep: Invalid range end" if locale is not C ([#81](https://github.com/jkroepke/helm-secrets/pull/81))

## [3.4.2] - 2021-02-19
### Changed
- Dev: Rename `master` branch to `main`

### Fixed
- "grep: Invalid range end" if locale is not C ([#79](https://github.com/jkroepke/helm-secrets/pull/79))

## [3.4.1] - 2021-01-23
### Fixed
- Handling `--` inside command line arguments
- Fix handling errors with remote files
- Strip yaml doc separator if the vault driver is used ([#70](https://github.com/jkroepke/helm-secrets/pull/70))
- Incompatibilities if sed links to gnu sed on MacOS ([#72](https://github.com/jkroepke/helm-secrets/pull/72))

## [3.4.0] - 2020-12-26
From this version, the installation on Helm 2 requires additional steps.
Check https://github.com/jkroepke/helm-secrets/wiki/Installation#helm-2

### Added
- Implement alternate syntax ([#52](https://github.com/jkroepke/helm-secrets/pull/52))
- Remote values support (supporting http:// and helm downloader plugins) ([#54](https://github.com/jkroepke/helm-secrets/pull/54))
- Let downloader plugin support remote files and all secrets drivers ([#55](https://github.com/jkroepke/helm-secrets/pull/55))
- Externalize custom vault driver logic. ([#63](https://github.com/jkroepke/helm-secrets/pull/63))
- Dev: Implement code coverage
- Dev: Test zsh compatibility

### Fixed
- Vault driver: If vault command failed, the script execution was not terminated. ([#61](https://github.com/jkroepke/helm-secrets/pull/61))

## [3.3.5] - 2020-10-16
### Added
- Better lookup for unix shells on Windows ([#42](https://github.com/jkroepke/helm-secrets/pull/42))

## [3.3.4] - 2020-09-09
### Added
- Allow overriding SOPS version on installation ([#40](https://github.com/jkroepke/helm-secrets/pull/40))
- Add separat download artefact on GitHub release

## [3.3.0] - 2020-08-28
### Added
- Don't check if file exists on edit ([#31](https://github.com/jkroepke/helm-secrets/pull/31))
- Better Windows support ([#28](https://github.com/jkroepke/helm-secrets/pull/28))
- Support parameters like --values=secrets.yaml ([#34](https://github.com/jkroepke/helm-secrets/pull/34))
- Added CentOS 7 as supported OS system ([#35](https://github.com/jkroepke/helm-secrets/pull/35))

## [3.2.0] - 2020-05-08
### Added
- Add Vault support ([#22](https://github.com/jkroepke/helm-secrets/pull/22))
- Secret driver to gain secrets from other sources then sops. ([#16](https://github.com/jkroepke/helm-secrets/pull/16))
- Remove name restriction ([#23](https://github.com/jkroepke/helm-secrets/pull/23))

### Changed
- Run unit tests on bash, dash and ash (busybox), too.

## [3.1.0] - 2020-04-27
### Added
- completion.yaml for helm shell auto-completion
- Tests for all `helm secrets` commands
- Added quiet flag for helm secrets ([#8](https://github.com/jkroepke/helm-secrets/pull/8))

### Changed
- Escape special chars in paths correctly ([#9](https://github.com/jkroepke/helm-secrets/pull/9))

## [3.0.0] - 2020-04-26
Started a fork of https://github.com/zendesk/helm-secrets

### Added
- POSIX compatibility ([#1](https://github.com/jkroepke/helm-secrets/pull/1))
- Optionally decrypt helm secrets in a temporary directory ([#5](https://github.com/jkroepke/helm-secrets/pull/5))
- Added CI tests ([#2](https://github.com/jkroepke/helm-secrets/pull/2))

### Changed
- Changed secrets.yaml prefix just to `secrets`. All files like `secrets*` are now decrypted
- Remove dependency against gnu-getops
- Remove run as root dependency on helm plugin install
- Verbose output is now on stderr
- Support all helm sub commands and plugins

[Unreleased]: https://github.com/jkroepke/helm-secrets/compare/v4.7.12...HEAD
[4.7.12]: https://github.com/jkroepke/helm-secrets/compare/v4.7.11...v4.7.12
[4.7.11]: https://github.com/jkroepke/helm-secrets/compare/v4.7.10...v4.7.11
[4.7.10]: https://github.com/jkroepke/helm-secrets/compare/v4.7.9...v4.7.10
[4.7.9]: https://github.com/jkroepke/helm-secrets/compare/v4.7.8...v4.7.9
[4.7.8]: https://github.com/jkroepke/helm-secrets/compare/v4.7.7...v4.7.8
[4.7.7]: https://github.com/jkroepke/helm-secrets/compare/v4.7.6...v4.7.7
[4.7.6]: https://github.com/jkroepke/helm-secrets/compare/v4.7.5...v4.7.6
[4.7.5]: https://github.com/jkroepke/helm-secrets/compare/v4.7.4...v4.7.5
[4.7.4]: https://github.com/jkroepke/helm-secrets/compare/v4.7.3...v4.7.4
[4.7.3]: https://github.com/jkroepke/helm-secrets/compare/v4.7.2...v4.7.3
[4.7.2]: https://github.com/jkroepke/helm-secrets/compare/v4.7.1...v4.7.2
[4.7.1]: https://github.com/jkroepke/helm-secrets/compare/v4.7.0...v4.7.1
[4.7.0]: https://github.com/jkroepke/helm-secrets/compare/v4.6.11...v4.7.0
[4.6.11]: https://github.com/jkroepke/helm-secrets/compare/v4.6.10...v4.6.11
[4.6.10]: https://github.com/jkroepke/helm-secrets/compare/v4.6.9...v4.6.10
[4.6.9]: https://github.com/jkroepke/helm-secrets/compare/v4.6.8...v4.6.9
[4.6.8]: https://github.com/jkroepke/helm-secrets/compare/v4.6.7...v4.6.8
[4.6.7]: https://github.com/jkroepke/helm-secrets/compare/v4.6.6...v4.6.7
[4.6.6]: https://github.com/jkroepke/helm-secrets/compare/v4.6.5...v4.6.6
[4.6.5]: https://github.com/jkroepke/helm-secrets/compare/v4.6.4...v4.6.5
[4.6.4]: https://github.com/jkroepke/helm-secrets/compare/v4.6.3...v4.6.4
[4.6.3]: https://github.com/jkroepke/helm-secrets/compare/v4.6.2...v4.6.3
[4.6.2]: https://github.com/jkroepke/helm-secrets/compare/v4.6.1...v4.6.2
[4.6.1]: https://github.com/jkroepke/helm-secrets/compare/v4.6.0...v4.6.1
[4.6.0]: https://github.com/jkroepke/helm-secrets/compare/v4.5.1...v4.6.0
[4.5.1]: https://github.com/jkroepke/helm-secrets/compare/v4.5.0...v4.5.1
[4.5.0]: https://github.com/jkroepke/helm-secrets/compare/v4.4.2...v4.5.0
[4.4.2]: https://github.com/jkroepke/helm-secrets/compare/v4.4.1...v4.4.2
[4.4.1]: https://github.com/jkroepke/helm-secrets/compare/v4.4.0...v4.4.1
[4.4.0]: https://github.com/jkroepke/helm-secrets/compare/v4.3.0...v4.4.0
[4.3.0]: https://github.com/jkroepke/helm-secrets/compare/v4.2.2...v4.3.0
[4.2.2]: https://github.com/jkroepke/helm-secrets/compare/v4.2.1...v4.2.2
[4.2.1]: https://github.com/jkroepke/helm-secrets/compare/v4.2.0...v4.2.1
[4.2.0]: https://github.com/jkroepke/helm-secrets/compare/v4.1.1...v4.2.0
[4.1.1]: https://github.com/jkroepke/helm-secrets/compare/v4.1.0...v4.1.1
[4.1.0]: https://github.com/jkroepke/helm-secrets/compare/v4.0.0...v4.1.0
[4.0.0]: https://github.com/jkroepke/helm-secrets/compare/v3.15.0...v4.0.0
[3.15.0]: https://github.com/jkroepke/helm-secrets/compare/v3.14.1...v3.15.0
[3.14.1]: https://github.com/jkroepke/helm-secrets/compare/v3.14.0...v3.14.1
[3.14.0]: https://github.com/jkroepke/helm-secrets/compare/v3.13.0...v3.14.0
[3.13.0]: https://github.com/jkroepke/helm-secrets/compare/v3.12.0...v3.13.0
[3.12.0]: https://github.com/jkroepke/helm-secrets/compare/v3.11.0...v3.12.0
[3.11.0]: https://github.com/jkroepke/helm-secrets/compare/v3.10.0...v3.11.0
[3.10.0]: https://github.com/jkroepke/helm-secrets/compare/v3.9.1...v3.10.0
[3.9.1]: https://github.com/jkroepke/helm-secrets/compare/v3.9.0...v3.9.1
[3.9.0]: https://github.com/jkroepke/helm-secrets/compare/v3.8.3...v3.9.0
[3.8.3]: https://github.com/jkroepke/helm-secrets/compare/v3.8.2...v3.8.3
[3.8.2]: https://github.com/jkroepke/helm-secrets/compare/v3.8.1...v3.8.2
[3.8.1]: https://github.com/jkroepke/helm-secrets/compare/v3.8.0...v3.8.1
[3.8.0]: https://github.com/jkroepke/helm-secrets/compare/v3.7.0...v3.8.0
[3.7.0]: https://github.com/jkroepke/helm-secrets/compare/v3.6.1...v3.7.0
[3.6.1]: https://github.com/jkroepke/helm-secrets/compare/v3.6.0...v3.6.1
[3.6.0]: https://github.com/jkroepke/helm-secrets/compare/v3.5.0...v3.6.0
[3.5.0]: https://github.com/jkroepke/helm-secrets/compare/v3.4.2...v3.5.0
[3.4.2]: https://github.com/jkroepke/helm-secrets/compare/v3.4.1...v3.4.2
[3.4.1]: https://github.com/jkroepke/helm-secrets/compare/v3.4.0...v3.4.1
[3.4.0]: https://github.com/jkroepke/helm-secrets/compare/v3.3.5...v3.4.0
[3.3.5]: https://github.com/jkroepke/helm-secrets/compare/v3.3.4...v3.3.5
[3.3.4]: https://github.com/jkroepke/helm-secrets/compare/v3.3.0...v3.3.4
[3.3.0]: https://github.com/jkroepke/helm-secrets/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/jkroepke/helm-secrets/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/jkroepke/helm-secrets/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/jkroepke/helm-secrets/releases/tag/v3.0.0
