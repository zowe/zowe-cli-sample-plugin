# Changelog

All notable changes to the Sample Plug-in for Zowe CLI will be documented in this file.

## Recent Changes

- BugFix: Updated dependencies for technical currency. [#210](https://github.com/zowe/zowe-cli-sample-plugin/pull/210)

## `4.1.0`

- Enhancement: Created the `send scrt` command as a tool that tests sending SCRT properties to an arbitrary REST service. [#147](https://github.com/zowe/zowe-cli-sample-plugin/pull/147)
- Enhancement: Isolated the `send check-status` operation into its own command. [#147](https://github.com/zowe/zowe-cli-sample-plugin/pull/147)

## `4.0.0`

- Major: Updated the Zowe sample plug-in to be compatible with Zowe V3. [#140](https://github.com/zowe/zowe-cli-sample-plugin/pull/140)
  - Enhancement: Added plug-in lifecycle example.
  - Enhancement: Removed the pluginHealthCheck property and function which was intended to confirm the health of the plugin, but is no longer supported by the Zowe SDK.
  - BugFix: Updated dependencies for technical currency.

## `3.0.0`

- Major: Updated for V2 compatibility. See the prerelease items below for more details.

## `3.0.0-next.202203241806`

- Fixed core and zosmf SDKs not included as plug-in dependencies. [#59](https://github.com/zowe/zowe-cli-sample-plugin/issues/59)

## `3.0.0-next.202104201456`

- Publish `@next` tag that is compatible with team config profiles.
- Added "sample" profile type and `list profile-args` command as example of loading arguments from profiles.
- Replaced `TestEnvironment` class with @zowe/cli-test-utils package.
- Added a local server that mocks the z/OSMF info endpoint for system tests.

## `2.0.4`

- BugFix: Update License headers. [#44](https://github.com/zowe/zowe-cli-sample-plugin/issues/44)

## `2.0.3`

- Update dependencies to conform with other plugins

## `2.0.2`

- Fix broken links
- Cut lts-incremental
- Update documentation
- Move CLI and Imperative into dev dependencies
- Update test snapshots
- Move to Zowe artifactory
- Update dependencies and check for circular dependencies

## `2.0.1`

- Update remaining instances of @brightside to @zowe
- Fix links
- Update snapshots

## `2.0.0`

- Change @brightside to @zowe