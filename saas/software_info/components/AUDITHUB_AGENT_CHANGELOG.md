---
sidebar_position: 6
sidebar_label: Scout
title: Software Changes
slug: scout-changelog
---
# Software Changes

## v1.2.2 - 2026-12-23
### Added
- Optionally reassess prior Scout findings from a selected AuditHub version during a diff review.
- Review a patch against the newer source tree with the diff command and container launcher.

## v1.2.1 - 2026-12-18
### Security
- Upgrade dependencies to remove dependence on orjson.

## v1.2.0 - 2026-12-09
### Added
- Added progress logging that shows work progress percentage and budget usage percentage periodically during Scout runs.
- Added resume option for resuming old runs.
- Added support for project wide context docs.
- Scout loads findings from past runs into its context.

### Changed
- Now only confirmed findings are reported by Scout. To get information about proposed but not-yet-investigated issues, one can resume the task.
- Scout exits successfully and publishes partial results when the configured budget alone stops a scan. A separate fatal error still produces a nonzero exit.
- Scout recovers completed findings and the current invocation's charges when the final checkpoint is stale or unreadable.

### Fixed
- Fix issue where Scout could not recover from an inconsistent internal state.

## v1.1.0 - 2026-11-17
### Added
- Specific reporting in report.md for budget exhaustion

### Changed
- Reporter text to clearly identify untriaged vs. triaged findings

### Fixed
- Communicate non-recoverable errors to AuditHub.
- Fix issue where the pipeline could get stuck in a loop that would exhaust the budget.
- Fix issue with AI accounting entries not being reported correctly.
- Improved error reporting for internal failures and exceptions.

## v1.0.6 - 2026-10-07
### Added
- Scout now provides an option to generate POCs for findings that are emitted during its scan. This is optional and can be enabled at task creation (off by default).

### Fixed
- Limit Scout's ability to compress finding write ups during internal triage.
## v1.0.5 - 2026-09-23
### Changed
- Improved finding write-ups. Finding write-ups are more detailed and provide more context for the user.

## v1.0.4 - 2026-09-17
### Changed
- Improved Scout's default configuration. Scout now does deeper analysis on the scan's scope while maintaining cost efficiency.
- Scout is less aggressive in dismissing issues when it cannot validate assumptions.

### Fixed
- Fixed an issue where the a single step of the pipeline was over-calculating the consumed budget.
## v1.0.3 - 2026-09-09
### Added
- Added Vanguard workflow to Scout's engineer personality.

### Changed
- Improved the findings write-up to provide clearer explanations and more detailed analysis of the results.

## v1.0.2 - 2026-08-26
### Added
- Added additional tools to the agent's runtime image.
- The agent now produces a markdown report that summarizes its runs.

### Changed
- Emitted findings no longer include recommendations.

### Fixed
- Fixed bug were the agent was executing a step twice
- Fixed an issue where findings titles were not displaying correctly in the UI.

## v1.0.1 - 2026-08-05
### Changed
- Increased the default budget given to the agent.

### Fixed
- Fixes an issue that would cause the agent to not finish all of the planned tasks.
- Fixes an issue where an unexpected file in a sub-agent's findings directory would discard valid findings.
- Fixes an issue where re-triaging a finding could duplicate it instead of updating it, leaving the duplicate unreviewed and stalling the run.

## v1.0.0 - 2026-07-30
### Initial release
