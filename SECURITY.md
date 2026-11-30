# Security Policy

## Supported versions

Only the latest `main` branch is supported with security fixes.

## Reporting a vulnerability

Please do **not** open a public issue for security problems.

Use GitHub's private vulnerability reporting: **Security → Report a vulnerability**, or contact [@mnshkv](https://github.com/mnshkv) directly. You will get a response within 7 days.

## Scope

- This plugin is a local wrapper: it launches a bundled Python MCP server that drives the Android SDK already installed on your machine (`adb`, `emulator`, `gradle`) and speaks MCP over stdio to BB's Agent Plugins bridge.
- It does not ship third-party binaries, does not phone home, and holds no secrets.
- The covered surface: `plugin.json`, `mcp.json`, `bin/android-mcp`, `scripts/`, bundled skills, and documentation in this repository.

## Hardening notes

- MCP servers are approved by a person in BB's **Agent Plugins** page; agents and the CLI can only request approval. Review `mcp.json` and `bin/android-mcp` before approving.
- The `shell` and `gradle` tools run commands on connected devices and in the project; keep agents scoped to projects you trust.
- If you use the JetBrains MCP Server integration (Android Studio plugin), its own security policy applies on top.