# Changelog

## [v1.32.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.32.1) (2026-12-29)

- Resolved security vulnerabilities in dependencies
  - `axios` minimum raised to `^1.21.0` (SNYK-JS-AXIOS-24337965, SNYK-JS-AXIOS-24337958, SNYK-JS-AXIOS-23188833)

## [v1.32.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.32.0) (2026-11-12)

- Enh
  - Branch create: optional `branch.publish_config.environments` (environment names) clones only the listed environments. `[]` clones none; omitting `publish_config` clones all environments, as before. The list is sent unchanged; an unknown name rejects with the API's 422 error object and no branch is created.
  - New type `IBranchPublishConfig` for the branch create payload (distinct from the entry/asset `PublishConfig`).
- Test
  - Unit tests for the branch create body with and without the environment list, a mocked 422 rejection and fetched branch fields. Type check for the optional field. Sanity API tests for create with two names, `[]`, an unknown name and a mix.

## [v1.31.3](https://github.com/contentstack/contentstack-management-javascript/tree/v1.31.3) (2026-11-02)

- Resolved security vulnerabilities in dependencies
  - `qs` updated to `~6.16.2` (SNYK-JS-QS-20943482, SNYK-JS-QS-21755395)
  - `follow-redirects` (via `axios`) updated to 1.16.2 (SNYK-JS-FOLLOWREDIRECTS-21249784, SNYK-JS-FOLLOWREDIRECTS-21280747, SNYK-JS-FOLLOWREDIRECTS-21762031)
- Tests: replaced hardcoded passwords, emails, API keys, tokens and MFA secrets with per-run generated values to resolve Snyk Code findings. No change to the published package.

## [v1.31.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.31.2) (2026-09-22)

- Resolved security vulnerabilities in dependencies

## [v1.31.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.31.1) (2026-07-30)

- Snyk fixes

## [v1.31.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.31.0) (2026-07-27)

- Enh
  - Entry variants: `contentType(...).entry(...).variants(variantUidOrUids, branchName?)` — optional second argument sets the CMA `branch` header for that variants scope (branch UID or alias). First argument accepts a variant UID string or an array of UIDs (comma-separated in the request path). Omitting `branchName` preserves previous behavior.
  - Entry variants: added `variants(uid).publish()` and `variants(uid).unpublish()`, calling the entry publish/unpublish endpoints with the variant payload nested under `entry`.
  - `publish()`/`unpublish()` (entry and entry variants) accept optional `headers` and `params`, merged into the underlying HTTP request.
- Test
  - Unit tests and sanity API tests for entry variants with an explicit branch, and for the new variant `publish()`/`unpublish()` methods.

## [v1.30.4](https://github.com/contentstack/contentstack-management-javascript/tree/v1.30.4) (2026-06-29)

- Update dependencies


## [v1.30.3](https://github.com/contentstack/contentstack-management-javascript/tree/v1.30.3) (2026-04-22)

- Update dependencies

## [v1.30.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.30.2) (2026-04-22)

- Update dependencies

## [v1.30.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.30.1) (2026-04-14)

- Enh
  - Dependency updates: `@contentstack/utils` to `^1.9.1`, `axios` to `^1.15.0`, `qs` to `^6.15.1`; dev dependency updates (Babel, webpack, test tooling, and related packages).

## [v1.30.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.30.0) (2026-04-13)

- Enh
  - Per-module CMA headers: `addHeader`, `addHeaderDict`, and `removeHeader` on stack resources and query builders (stack shares one map; other modules copy-on-write). Backward compatible if unused.
- Test
  - Unit + sanity coverage for header APIs; minor sanity robustness (taxonomy 412, nested GF plan skip, entry update timeout).

## [v1.29.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.29.2) (2026-04-06)

- Fix
  - Improve default `logHandler` error formatting when the error payload is a string (prevents blank "An error occurred due to ." messages during network/socket retry failures)
- Enh
  - Dependency update: bump `lodash` to `4.18.1` to address reported vulnerabilities

## [v1.29.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.29.1) (2026-03-23)

- Fix
  - DeveloperHub URL mapping for custom region
- Enh
  - AM 2.0 test cases updates

## [v1.29.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.28.0) (2026-03-16)

- Enh
  - Added support for branch settings

## [v1.28.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.27.5) (2026-03-02)

- Enh
  - Added DAM 2.0 query support

## [v1.27.6](https://github.com/contentstack/contentstack-management-javascript/tree/v1.27.5) (2026-02-23)

- Fix
  - Skip token refresh on 401 when API returns error_code 161 (environment/permission) so the actual API error is returned instead of triggering refresh and a generic "Unable to refresh token" message
  - When token refresh fails after a 401, return the original API error (error_message, error_code) instead of the generic "Unable to refresh token" message

## [v1.27.5](https://github.com/contentstack/contentstack-management-javascript/tree/v1.27.5) (2026-02-11)

- Fix
  - Concurrency queue: when response errors have no `config` (e.g. after network retries exhaust in some environments, or when plugins return a new error object), the SDK now rejects with a catchable Error instead of throwing an unhandled TypeError and crashing the process
  - Hardened `responseHandler` to safely handle errors without `config` (e.g. plugin-replaced errors) by guarding `config.onComplete` and still running queue `shift()` so rejections remain catchable
  - Added optional chaining for `error.config` reads in the retry path and unit tests for missing-config scenarios

## [v1.27.4](https://github.com/contentstack/contentstack-management-javascript/tree/v1.27.4) (2026-02-02)

- Fix
  - Removed content-type header from the release delete method
  - Plugin `onResponse` hook is now called for error responses; errors handled by the concurrency queue (e.g. 5xx, retries exhausted) were previously not running plugin hooks

## [v1.27.3](https://github.com/contentstack/contentstack-management-javascript/tree/v1.27.3) (2026-01-21)

- Fix
  - Skip token refresh and preserve error_code 294 when 2FA is required (error_code 294 with 401 status) to prevent error code conversion from 294 to 401

## [v1.27.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.27.2) (2026-01-12)

- Enhancement
  - Improved error messages
  - params support in entry variants update

## [v1.27.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.27.1) (2026-01-5)

- Fix
  - Resolve qs dependency version

## [v1.27.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.27.0) (2025-12-15)

- Enhancement
  - Refactored region endpoint resolution to use centralized `@contentstack/utils` package
  - Improved region handling flexibility by leveraging shared utility functions

## [v1.26.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.26.0) (2025-10-20)

- Enhancement
  - Added taxonomy localization support

## [v1.25.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.25.1) (2025-10-06)

- Fix
  - Updated delay handling to use centralized external configuration in SDK interceptor

## [v1.25.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.25.0) (2025-09-03)

- Enhancement
  - Added publish_all_localized param in bulk publish/unpublish

## [v1.24.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.24.0) (2025-08-18)

- Feat
  - Added Support for MFA

## [v1.23.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.23.1) (2025-07-28)

- Fix
  - Add asset types support in bulk operations

## [v1.23.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.23.0) (2025-07-28)

- Feature
  - Added new getReferences method to Asset class for retrieving asset references
  - Added comprehensive test coverage for Asset getReferences method across all test suites
  - Dependency updates

## [v1.22.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.22.0) (2025-07-07)

- Enhancement
  - AWS-AU Region support added
- Fix
  - Fixed branch header conflits

## [v1.21.7](https://github.com/contentstack/contentstack-management-javascript/tree/v1.21.7) (2025-06-30)

- Fix
  - Fixed Request-URI Too Large error

## [v1.21.6](https://github.com/contentstack/contentstack-management-javascript/tree/v1.21.6) (2025-06-11)

- Fix
  - Revert Retry Logic modification on x-ratelimit-remaining Header

## [v1.21.5](https://github.com/contentstack/contentstack-management-javascript/tree/v1.21.5) (2025-06-09)

- Enhancement
  - Preview token support added

## [v1.21.4](https://github.com/contentstack/contentstack-management-javascript/tree/v1.21.4) (2025-06-02)

- Enhancement
  - Retry Logic modification on x-ratelimit-remaining Header

## [v1.21.3](https://github.com/contentstack/contentstack-management-javascript/tree/v1.21.3) (2025-05-26)

- Enhancement
  - Update addSettings Method to Support Generic Stack Settings Update

## [v1.21.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.21.2) (2025-05-19)

- Enhancement
  - Added preview token generation.

## [v1.21.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.21.1) (2025-05-12)

- Fix
  - Fixed unexpected fallback_locale behavior during direct locale updates.

## [v1.21.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.21.0) (2025-05-05)

- Enhancement
  - Region support added

## [v1.20.3](https://github.com/contentstack/contentstack-management-javascript/tree/v1.20.3) (2025-04-21)

- Fix
  - Handle the sanity tests when ENVs are not provided

## [v1.20.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.20.2) (2025-04-14)

- Fix
  - Handle api_version chaining and ensure backward compatibility

## [v1.20.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.20.1) (2025-04-07)

- Fix
  - Ensure 'api' is replaced with 'app' in uiHostName regardless of position

## [v1.20.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.20.0) (2025-04-01)

- Feature
  - Added OAuth support
  - Added the Unit Test cases and added sanity test case for OAuth
  - Handle retry the requests that were pending due to token expiration
  - Updated Axios Version
- Enhancement
  - Added stack headers in global fields response
  - Added buffer upload in assets

## [v1.19.5](https://github.com/contentstack/contentstack-management-javascript/tree/v1.19.5) (2025-03-17)

- Fix
  - Added AuditLog in the stack class
  - Fixed the Unit Test cases and added sanity test case for audit log

## [v1.19.4](https://github.com/contentstack/contentstack-management-javascript/tree/v1.19.4) (2025-03-10)

- Fix
  - added fix for variants import
  - excludec stackHeaders from entry data assignment

## [v1.19.3](https://github.com/contentstack/contentstack-management-javascript/tree/v1.19.3) (2025-02-24)

- Fix
  - Added proper assertions for test cases

## [v1.19.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.19.2) (2025-02-11)

- Enhancement
  - Added support for nested global fields.
  - Added api_version support for variants

## [v1.19.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.19.1) (2025-01-27)

- Feature
  - Added support for get entry references
  - Added delay sanity testcases
  - Axios, webpack, form-data, qs version bump

## [v1.19.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.19.0) (2025-01-13)

- Feature
  - Release 2.0 feature

## [v1.18.4](https://github.com/contentstack/contentstack-management-javascript/tree/v1.18.4) (2024-11-22)

- Enhancement
  - Added support for response headers.

## [v1.18.3](https://github.com/contentstack/contentstack-management-javascript/tree/v1.18.3) (2024-11-8)

- Fix
  - Fixed incorrect input type for bulk delete operation

## [v1.18.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.18.2) (2024-10-3)

- Fix
  - Variants testcases Added
  - Node v22 support

## [v1.18.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.18.1) (2024-09-27)

- Fix
  - Variants testcases Added

## [v1.18.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.18.0) (2024-09-12)

- Feature
  - Variants Support Added

## [v1.17.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.17.2) (2024-08-28)

- Fix
  - QS version bump

## [v1.17.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.17.1) (2024-08-23)

- Fix
  - Axios version bump

## [v1.17.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.17.0) (2024-07-02)

- Enhancement
  - Fixed package publish issue in github workflow
  - Added Taxonomy permission roles test cases
  - SNYK issues - Upgraded axios and slack/bolt packages version

## [v1.16.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.16.2) (2024-06-24)

- Enhancement
  - Added update content type without fetch method

## [v1.16.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.16.1) (2024-05-08)

- Fix
  - Fix for `fs` not found issue in web build

## [v1.16.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.16.0) (2024-04-09)

- Feature
  - Get languages of an entry

## [v1.15.4](https://github.com/contentstack/contentstack-management-javascript/tree/v1.15.4) (2024-03-28)

- Fixes and Enhancement
  - delete stack implemetation and test cases
  - sanity test and dependency upgrades

## [v1.15.3](https://github.com/contentstack/contentstack-management-javascript/tree/v1.15.3) (2024-02-16)

- Fix
  - Fix for updating entry

## [v1.15.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.15.2) (2024-02-09)

- Fix
  - Adds params support in taxonomy export method
  - Adds sanity test cases

## [v1.15.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.15.1) (2024-01-29)

- Feature
  - Taxonomy Import/Export test cases are added

## [v1.15.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.15.0) (2024-01-23)

- Feature
  - Taxonomy Import/Export feature added

## [v1.14.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.14.1) (2024-11-23)

- Fixes
  - Fix for validating the data while updating entries with assets

## [v1.14.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.14.0) (2023-12-19)

- Feature
  - Management token feature added

## [v1.13.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.13.1) (2023-12-13)

- Fixes
  - Fix for issue while updating entries with assets

## [v1.13.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.13.0) (2023-11-21)

- Feature
  - Teams API support
  - Early Access Header support

## [v1.12.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.12.0) (2023-10-17)

- Feature
  - Types support for Taxonomy feature
  - Types support for Terms feature
- Fixes
  - Correction in refreshToken error message

## [v1.11.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.11.0) (2023-09-03)

- Fixes and Enhancements
  - Allows contenttype in asset upload
  - Taxonomy feature addition
  - Terms feature addition

## [v1.10.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.10.2) (2023-08-23)

- Fixes and Enhancements
  - RefreshToken error handling
  - Handling workflow response of object format
  - Support for overwrite flag in Contenttype and Global fields import functionality

## [v1.10.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.10.1) (2023-08-01)

- Fixes:
  - Token leak
  - Users type
  - ContentstackCollection type
  - Environment param type
- Enhancements
  - Adds Auditlogs functions
  - Contenttype references function

## [v1.10.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.10.0) (2023-07-21)

- Fixes
  - Fixes Breaking Changes

## [v1.9.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.9.0) (2023-07-19)

- Features:
  - NRP support added
  - Audit logs APIs support
  - Contenttype References API support
- Fixes:
  - Type correction for ContentstackCollection
  - Type correction for BulkOperation
  - Type correction for Environment parameter

## [v1.8.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.8.0) (2023-05-11)

- Feature
  - Branches Compare and Merge feature added.

## [v1.7.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.7.0) (2023-04-04)

- Feature
  - Marketplace API support added.

## [v1.6.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.6.1) (2022-12-09)

- Bug Fix
- SSO get stack details Latest

## [v1.6.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.6.0) (2022-10-19)

- Feature
- OAuth token refresh function added

## [v1.5.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.5.0) (2022-08-10)

- Feature
- App creation, fetch and update
- App configuration
- App Installation and getting installation details

## [v1.4.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.4.0) (2022-07-26)

- Bug Fix
- Delete: Set entry workflow and asset download
- Asset Download
- Set Entry workflow stages
- OAuth token authorisation

## [v1.2.4](https://github.com/contentstack/contentstack-management-javascript/tree/v1.2.4) (2021-07-19)

- Bug Fix
  - Form data upload timeout on retrying rate limit error issue resolved

## [v1.2.3](https://github.com/contentstack/contentstack-management-javascript/tree/v1.2.3) (2021-06-21)

- Bug Fix
  - Request Timeout retry support added

## [v1.2.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.2.2) (2021-05-26)

- Bug Fix
  - Organization Specific get all Stack: Get Stack for specific organization from org_uid
  - Resolved: Entry Publish and Update not work after find function
  - Resolved: Workflow update issue on fetchAll function
- Document Update
  - `update` Entry example code update

## [v1.2.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.2.1) (2021-03-19)

- Bug Fix
  - User get details: Include organization functions for `is_owner` of the organization

## [v1.2.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.2.0) (2021-03-12)

- Bug Fix
  - Release Items issue for API key resolved
- Enhancement
  - Request concurrency added in SDK
- New Feature
  - Workflow module support added

## [v1.1.2](https://github.com/contentstack/contentstack-management-javascript/tree/v1.1.2) (2021-01-07)

- Bug Fix
  - Retry count on multiple request failure

## [v1.1.1](https://github.com/contentstack/contentstack-management-javascript/tree/v1.1.1) (2020-10-23)

- Bug Fix
  - Stack initialization issue

## [v1.1.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.1.0) (2020-10-23)

- Bug Fix
  - Owner of organization can access stack function

## [v1.0.0](https://github.com/contentstack/contentstack-management-javascript/tree/v1.0.0) (2020-09-23)

- Initial release for Contentstack CMA base JS management SDK
