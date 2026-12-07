# appdyno for Claude

**English** · [Türkçe](README.tr.md)

This plugin adds [appdyno](https://github.com/fatihcimen/appdyno) to Claude: an MCP server that lets Claude drive, test and measure your iOS and Android app, on simulators, emulators and real phones. Claude reads the screen as elements, taps, types and swipes, sends a push, opens a deep link, and measures how the app starts and scrolls. Every action answers with the screen once it has settled. It all runs on your Mac, with no cloud and no telemetry.

The plugin holds one thing: the entry that starts appdyno's MCP server. It has no skills, commands or hooks.

## Install

In a Claude Code session:

```text
/plugin install appdyno --marketplace fatihcimen/appdyno-claude-plugin
```

Or from your shell:

```sh
claude plugin marketplace add fatihcimen/appdyno-claude-plugin
claude plugin install appdyno@appdyno
```

If you already added appdyno another way, with `appdyno install` or `claude mcp add`, take that entry out with `npx -y appdyno@1.5.1 install --remove` or `claude mcp remove appdyno`. Otherwise Claude Code starts two servers and lists every tool twice.

## What you need

- A Mac, and Node 22 or newer.
- For an iOS simulator or an iPhone: Xcode, and iOS 17 or newer.
- For an Android emulator or phone: `adb`, from Android Studio or Google's platform tools, and Android 8.0 (API 26) or newer.

`npx -y appdyno@1.5.1 doctor` says what this Mac is missing. [Install](https://github.com/fatihcimen/appdyno#install) gets a phone ready.

## Try it

Start a simulator or an emulator, or connect a phone, and ask:

- "List the devices."
- "Open my app, go through checkout, and tell me what breaks."
- "Send my app a push and tell me what it shows."
- "Measure my app's cold launch and keep it as a baseline."

With no app of your own, build the [shop example](https://github.com/fatihcimen/appdyno/blob/main/docs/examples/shop/README.md), a small iOS app with one bug left in on purpose, and ask Claude to buy three of one product.

## Where it runs

The server is local: Claude starts it on your Mac as a command. From this plugin it loads in Claude Code, and in Cowork when the session runs on your computer. Chat, on the web, in the desktop app and in the mobile apps, does not start a plugin's local server, so there the plugin does nothing. For the desktop app's chat, add appdyno as [Claude Desktop](https://github.com/fatihcimen/appdyno/blob/main/docs/guides/clients.md#claude-desktop) says.

If Cowork or the desktop app says `spawn npx ENOENT`, the app cannot find Node: see [An app cannot find npx or adb](https://github.com/fatihcimen/appdyno/blob/main/docs/guides/clients.md#an-app-cannot-find-npx-or-adb).

## What it runs, and what it fetches

Claude starts `npx -y appdyno@1.5.1 mcp`. npx fetches that exact version of the `appdyno` package, MIT licensed, from the npm registry, and runs it. The server talks to Claude over stdio and opens no network listener.

appdyno has no telemetry and sends nothing of yours anywhere unless you ask. Among what it fetches:

- appdyno's helper for an iOS simulator, under 1 MB, from the release's page on GitHub, the first time a simulator needs it. It is used only if its sha256 is the one the package carries; otherwise it is built on your Mac.
- Perfetto's trace processor, from Google's release on GitHub, the first time an Android trace needs it, checked by its sha256.
- `adb`, an Android emulator and its system image, and Google's bundletool, only after you say yes to Google's terms or to the download.
- A push goes to Apple's or Google's service only once you set that service up with `appdyno push setup`.

[Nothing leaves the machine](https://github.com/fatihcimen/appdyno/blob/main/SECURITY.md#nothing-leaves-the-machine) says more on each, and [SECURITY.md](https://github.com/fatihcimen/appdyno/blob/main/SECURITY.md) says what the server can and cannot do. Use a test device and test accounts.

## Versions

This plugin runs appdyno 1.5.1. Each appdyno release moves the plugin to that version. `claude plugin update appdyno@appdyno` takes the newest.

## Documentation and help

- [appdyno's documentation](https://github.com/fatihcimen/appdyno/blob/main/docs/README.md)
- [Every tool](https://github.com/fatihcimen/appdyno/blob/main/docs/reference/tools.md)
- [Issues](https://github.com/fatihcimen/appdyno/issues)

## License

MIT. See [LICENSE](LICENSE).
