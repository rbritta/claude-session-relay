# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project aims to
follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- The workflows run on `actions/setup-node` 7.2.0 and `softprops/action-gh-release` 3.0.6.

## [0.3.2] - 2026-11-30

### Fixed
- **A stuck action no longer holds up the window.** A window serves one request at a time, and a `rename` whose
  title box never closed (the paste or the Enter did not land with the window in the background) kept every request
  behind it waiting until someone touched the window. The rename box now gets 10 seconds: then it is closed and the
  rename is answered with an error. Any action still running after 60 seconds is answered `timed out` as well. In
  both cases the window goes on to the next request.

### Added
- The heartbeat says what the window is doing: `busy` is `{ id, action, since }` while a request is being served and
  `null` otherwise, so a client that gave up waiting can tell a busy window from a gone one.

## [0.3.1] - 2026-11-14

No change in what the extension does: the project around it.

### Added
- `ci.yml` runs the build and the tests on Ubuntu and Windows with Node 22 and 24, with a coverage summary in the
  job log, and keeps the VSIX as an artifact.
- The release notes are this file's section for the tagged version (`tools/release-notes.js`, which refuses a tag
  that does not name the version in `package.json`), with tests for it and for the version.
- Tests for the extension itself (`src/extension.js`) in a stand-in for the VS Code api: the inbox and heartbeat of a
  window, each action mapped to Claude Code's commands, rename refused while the window has focus, the settings that
  keep a window quiet, the ai-threads handoff file and the hook commands.
- AGENTS.md (for AI coding agents), TODO.md (the roadmap), issue forms, a weekly Dependabot check of the workflows,
  and a `package-lock.json` (there are no dependencies) so CI installs with `npm ci`.

### Changed
- The tests run on `node:test` (`node --test`), so each test is reported on its own and coverage comes from Node
  itself; `npm run coverage` prints the summary.
- The README follows the shape of its sibling projects (badges, a link line, the family table, how to develop) and
  lists the `claudeSessionRelay.aiThreadsHome` setting.
- The examples and test fixtures use generic paths.

## [0.3.0] - 2026-11-14

### Added
- **Auto-start can hand its prompt to [ai-threads](https://github.com/rbritta/ai-threads).** With the new
  setting `claudeSessionRelay.aiThreadsHome` and ai-threads' hooks installed for the conversation's Claude
  account, the start hook queues the claimed prompt in ai-threads' inbox for that session instead of arming a
  watch of its own, so one tool arms the watch and delivers in each conversation. Without the setting or the
  hooks, or if the handoff fails, auto-start works as before.

## [0.2.1] - 2026-11-14

### Fixed
- **Auto-start no longer deletes the file Claude Code watches.** Claude Code keeps one file watcher per
  conversation, shared by every hook that asks for one; deleting the start file after the wake could take
  that watcher down for another tool watching in the same conversation. The wake now claims the file with an
  exclusive `<session>.claimed` marker and empties it in place; delivered files and markers are removed after
  7 days.

### Documentation
- The workspace naming rule (`{ pattern, name }`, first match wins) is documented as a shared convention that
  other tools naming the same folders can read.

## [0.2.0] - 2026-11-04

### Added
- **Auto-start.** `new` with `"start": true` sends the prompt instead of typing it in: the
  conversation starts working on its own, and the reply carries `started` and the new
  `session` id. It works through an opt-in Claude Code hook (`src/hook.js`), installed with the
  command *Claude Session Relay: Install auto-start hook* or `relay hook install`, and removed
  the same way. The hook acts only in a conversation that was just opened with a prompt waiting
  for it; everything else finds nothing to do.
- `relay new ... --start` and `relay hook install | remove | status`.
- A reply can carry what the action returned (`started`, `session`, `note`).

## [0.1.1] - 2026-11-04

### Security
- The inbox folder of each window, and the files in it, are now readable by their owner only on
  Linux and macOS. Before, other users of the machine could read the heartbeat (folders and tab
  titles), and a world-writable inbox let them queue requests.
- CI runs with a read-only token, actions are pinned to commit SHAs, and Dependabot keeps them
  current.

### Changed
- A request that waited more than 5 minutes for a window is answered `expired: ...` instead of
  being run, so a window opened later does not act on something its client gave up on.
- Replies nobody read and leftover temp files are removed after 10 minutes.

### Fixed
- The fallback window name is the folder's base name on every OS (a Windows path read on Linux
  kept the whole path).

### Added
- Tests for the request loop (order, errors, close-window, expiry, two windows with one name) and
  for the `relay` command line against a simulated window, run on Linux, Windows and macOS.

## [0.1.0] - 2026-11-02

### Added
- A file inbox per VS Code window, named after its folder or by `claudeSessionRelay.workspaces`
  rules.
- Actions `new`, `open`, `close`, `rename`, `tabs` and `closeWindow` over the Claude Code tabs
  of the window. `new` and `open` can type a prompt into the input box.
- A heartbeat file per window (`.window.json`) with its folders, account, focus and tabs.
- The `relay` command line client.
- `claudeSessionRelay.claudeConfigDir` to listen only under one Claude account.

[Unreleased]: https://github.com/rbritta/claude-session-relay/compare/v0.3.1...HEAD
[0.3.1]: https://github.com/rbritta/claude-session-relay/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/rbritta/claude-session-relay/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/rbritta/claude-session-relay/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/rbritta/claude-session-relay/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/rbritta/claude-session-relay/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/rbritta/claude-session-relay/releases/tag/v0.1.0
