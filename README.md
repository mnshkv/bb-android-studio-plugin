# bb-android-studio-plugin

**Use Android devices and Android Studio from [BB](https://getbb.app): builds, tests, emulators, screenshots, UI automation, logcat — over MCP.**

The Android counterpart of [bb-xcode-plugin](https://github.com/mnshkv/bb-xcode-plugin): where the Xcode plugin activates the MCP server Apple built into Xcode, this plugin ships its own stdio MCP server over `adb`, `emulator`, and `gradle` — because Android Studio, unlike Xcode, does not export one.

Packaged as an [Agent Plugins 1.0](https://agent-plugins.org/specification) directory and wired into BB through the **Agent Plugins** bridge. Ported from [mnshkv/kimi-android-studio-plugin](https://github.com/mnshkv/kimi-android-studio-plugin).

## Features

| Area | Tools |
| --- | --- |
| Discovery | SDK/adb/emulator paths, connected devices, AVD list |
| Emulators | Boot an AVD and wait for it, stop, wait-for-boot |
| Apps | Install / uninstall / launch APKs |
| UI automation | Screenshots (PNG back to the agent), uiautomator hierarchy dumps, tap, swipe, text input, key events |
| Logs | logcat with filters, device shell |
| Builds | Any gradle task via the project's `gradlew` (`build`, `test`, `assembleDebug`, ...), task discovery |

19 tools in one stdio server, Python 3 standard library only.

## Requirements

- Android SDK with `platform-tools` (`adb`); `ANDROID_SDK_ROOT` / `ANDROID_HOME` honored
- For device features: an emulator (create one in Android Studio's Device Manager) or a physical device with USB debugging
- Python 3 on `PATH`
- BB with the **Agent Plugins** plugin installed (one-time, from the BB Community marketplace)

## Install

Install the Agent Plugins bridge once:

```bash
bb plugin install agent-plugins --yes
```

Then install this package:

```bash
# straight from Git
bb agent-plugins install git:https://github.com/mnshkv/bb-android-studio-plugin.git

# or from a local checkout while developing
bb agent-plugins install /path/to/bb-android-studio-plugin
```

Approve the `android` stdio server in BB: open **Agent Plugins** in the sidebar (or the bottom-left panel) and click **Approve**. Only a person can approve an MCP server — agents and the CLI can only ask.

Start a new thread/session. The `android-studio-mcp` skill appears as a slash command, and the 19 tools become callable through the bridge's `agent_plugins_*` tools.

## Usage

Open your Android/KMP project and just ask:

- "Build the app and fix any compile errors" (uses the project gradlew)
- "Boot the Pixel emulator, install the debug APK, and check that the home screen renders" (screenshot back to the agent)
- "Tap through onboarding and take a screenshot at each step"
- "Run the unit tests for the shared module and summarize failures"

The bundled `android-studio-mcp` skill documents all 19 tools and typical workflows.

## Optional: Android Studio IDE tools

The bundled server covers devices, adb, and gradle. Editor-level tools (build from the IDE, run configurations, refactoring, file search, terminal) come from Android Studio's own MCP Server (2025.2+; older builds need JetBrains' MCP Server plugin, which `scripts/install-jetbrains-mcp-plugin.sh` installs):

1. In Android Studio: **Settings → AI → MCP Server** (older builds: **Tools → MCP Server**) → **Enable MCP Server**.
2. Click **Copy HTTP Stream Config** (or **Copy Stdio Config**) and add that entry to this package's `mcp.json`.
3. Because this package installs from Git, edit a local checkout and install it by path (`bb agent-plugins install /path/to/bb-android-studio-plugin`), then approve the new server in **Agent Plugins**.

This package wires only the `android` server by default. The IDE server works only while Android Studio is running.

## How it works

```
BB ──Agent Plugins bridge──▶ bin/android-mcp (Python 3, zero deps)
                                      ├── adb      devices, install, ui, logcat, shell
                                      ├── emulator AVD boot/stop
                                      └── gradlew  builds & tests
```

- `mcp.json` declares one stdio server; `skills/` is discovered per the Agent Plugins spec.
- The server resolves the Android SDK from `ANDROID_SDK_ROOT` / `ANDROID_HOME` / `~/Library/Android/sdk`, falling back to tools on `PATH`.

## Layout

```
bb-android-studio-plugin/
├── plugin.json                              # Agent Plugins manifest
├── mcp.json                                 # stdio server: python3 ./bin/android-mcp
├── bin/android-mcp                          # adb / emulator / gradle MCP server
├── scripts/install-jetbrains-mcp-plugin.sh  # optional IDE plugin installer
└── skills/android-studio-mcp/SKILL.md
```

Because the package follows Agent Plugins 1.0, the same directory also installs in any other client that implements the spec.

## Security

See [SECURITY.md](SECURITY.md).

## License

MIT.