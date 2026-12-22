---
name: manifest
description: Driver manifest for spine-driver-agent-device. Data, not instructions — the blocks spine-toolkit reads to learn which tools drive an app, which surfaces they reach, and what each surface supports.
---

# spine-driver-agent-device Manifest

> This skill is **data**, not instructions. spine-toolkit reads the blocks below by invoking this
> skill; there is no procedure here to follow.

Adapter for `agent-device` (callstack), which runs as an MCP server via `agent-device mcp`. The
plugin ships it: its `.mcp.json` runs `agent-device@0.22.4` through `npx`, so installing the driver
registers the server in Claude Code and in Codex. The pin is exact, because `agent-device` breaks
its tool arguments within a minor line too. The tables were written against v0.21.0. On v0.22.4 an
iOS simulator passed `drag`, `gesture`, `video`, `reset_state`, `push`, `biometrics`, `performance`
and `multi_device`; `multi_device` also passed on two physical iPhones on iOS 27.3 and on two Android
emulators on API 35. It is not declared on `android-device`, which has not had two phones to check
it on. `hold` passed on an iOS simulator: a 5-second hold, read off a screen recording frame by frame.
It is not declared on `ios-device`, `android-emulator` or `android-device`, which have not been checked. The other rows were not re-checked on v0.22.4.

## Driver

The key in this plugin's `.mcp.json` is `agent-device`, the one the server's own MCP configuration
snippet prints, so it leads; Claude Code names the plugin's server
`plugin_spine-driver-agent-device_agent-device`, which follows. The two punctuation variants are for
anyone who registered the server by hand under those instead.

namespace = agent-device, plugin_spine-driver-agent-device_agent-device, agentdevice, agent_device

## Daemons

The server starts one background service, `daemon.js`, and every chat on the machine shares it: the
sessions of other chats live in it too. It exits by itself about 5 minutes after its last session
closes, and the runner under it stays warm as long. A stage that opened a session ends it by closing
that session by name, never by stopping the service. The `session` tool of the server lists every open
session with its name and device.

process = agent-device/dist/src/internal/daemon.js
ends = session

## Targets

ios-simulator
ios-device
android-emulator
android-device
macos
linux
browser

## Capabilities: ios-simulator

launch stop install reset_state
ui_tree find assert screenshot video logs
tap type swipe gesture drag hold key
deeplink permissions alerts push biometrics location
performance
record_replay multi_device

## Capabilities: ios-device

launch stop install
ui_tree find assert screenshot video logs
tap type swipe drag key
deeplink alerts
performance
multi_device

## Capabilities: android-emulator

launch stop install reset_state
ui_tree find assert screenshot video logs
tap type swipe gesture drag key
deeplink permissions alerts push biometrics location network_conditions
performance
record_replay multi_device

## Capabilities: android-device

launch stop install reset_state
ui_tree find assert screenshot video logs
tap type swipe gesture drag key
deeplink permissions alerts push network_conditions
performance
record_replay

## Capabilities: macos

launch stop
ui_tree find assert screenshot video logs
tap type
deeplink alerts
performance

## Capabilities: linux

launch stop
ui_tree screenshot
tap type

## Capabilities: browser

launch stop
ui_tree find assert screenshot
tap type
viewport
record_replay

## Procedure

**Ask the server before planning around a surface.** `agent-device capabilities --platform
<platform>` — or `--device`/`--udid`/`--serial` for one target — answers `{ device,
availableCommands }` for that exact device. The answer narrows this table and never widens it: a
capability absent from the block above stays unsupported even when `availableCommands` lists its
command.

Two narrowings are worth expecting. A physical iPhone discovered only through `xctrace` runs the
XCTest backend, which drives open, close, interactions, snapshots and screenshots but not install,
logs, recording, deep links or performance sampling; a CoreDevice-backed device has all of them.
And the modular platform packages are per-backend, so a surface this table declares may simply be
absent from a given machine.

**A physical iPhone needs your own signing.** The server builds an XCTest runner and installs it on
the phone, and by default the runner is signed for the team of `agent-device`'s authors, so the
first `open` fails with `xcodebuild build-for-testing failed` and the runner log says `No Account
for Team`. The server reads the signing only from its environment, not from its config file: set
`AGENT_DEVICE_IOS_TEAM_ID` to a team the machine's Xcode has an account for and
`AGENT_DEVICE_IOS_BUNDLE_ID` to a bundle id of that team's own, such as
`com.example.agentdevice.runner`, in the environment the agent session starts from, then start the
session again. Never put either into this plugin's `.mcp.json`: they belong to each user. When the
run ends, the runner stays on the phone as `<bundle id>.uitests.xctrunner`; uninstall it if the owner
asked for a clean phone.

**The screen cannot be read while a finger is held.** A `longpress` keeps the session busy for its
whole duration, so what the screen shows during the hold is read off a recording. Start it with
`record start` as its own call before the `batch`: inside `batch` it fails with
`bounded_composite_resource_unsupported`. Put the steps up to and including the hold in the `batch`, so
nothing the app times runs out between them, then `record stop`. Beside the video the server writes
`<name>.gesture-telemetry.json`, which gives when the hold started and how long it lasted; extract the
frames of that window with `ffmpeg` and read the state off them.

**`diff screenshot` is not declared.** It exists in the CLI and in the command reference, but the
MCP `diff` tool locks its `kind` field to `snapshot`, so pixel-baseline comparison is unreachable
from this transport.

Prefer the accessibility snapshot to a screenshot for reading state. Screenshots and video are
evidence, not inspection, and the tree is an order of magnitude cheaper.

Do not pin a device. Choose the target from what is attached, and pass an explicit
`--device`/`--udid`/`--serial` when more than one candidate is equally preferred — the server
refuses to guess and fails with `AMBIGUOUS_MATCH` rather than answering about a device nobody
selected.

Open the session under the name the orchestrator gives for the task, never under `default`: the
default session belongs to whoever opened it first, and a name that is the task's own is the one the
orchestrator can find and close. The folder that `agent-device device status` prints for a session is
the working folder of the shared daemon, the folder of whichever chat started it, and not the project of
whoever opened the session: tell sessions apart by name and device, never by that folder.

To drive several devices at once, open each with its own `session` and its own `udid` or `serial`,
and pass that `session` on every later command: with two sessions live, a command without one fails
with `AMBIGUOUS_MATCH`. Close every session the run opened when it ends, with `shutdown` for a
simulator the run booted itself.

The response level (`digest`, `default`, `full`) belongs to the server process, set through
`AGENT_DEVICE_RESPONSE_LEVEL` or its config file. A tool call that passes `responseLevel` fails with
`INVALID_ARGS`, and so does one that wraps its target in `target`: a ref, a selector or `x`/`y` go
at the top level of the call.

`target_covered` means the element is under something else, and the refusal names what. Dismiss
that or scroll the element clear, then press it again; pressing its coordinates instead hits the
thing on top.

The server also drives tvOS, Android TV, Amazon Vega OS and HarmonyOS. Core's surface vocabulary has
no names for those, so they are not declared here; they arrive when a platform that produces them
does.

Leave the app stopped when the run ends, and restore anything `settings` changed.
