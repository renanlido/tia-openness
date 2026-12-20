# PLCWare — for Siemens TIA Portal V16 to V21

[![Download](https://img.shields.io/github/v/release/renanlido/tia-openness?label=download&filter=app-v*&color=2ea44f)](https://github.com/renanlido/tia-openness/releases/latest)
[![MCP npm](https://img.shields.io/npm/v/%40renanlido%2Ftia-openness-mcp?label=tia%20MCP&color=blue)](https://www.npmjs.com/package/@renanlido/tia-openness-mcp)
[![License](https://img.shields.io/badge/license-Proprietary-red)](EULA.md)

> **Try it free for 30 days.** The trial is self-serve, includes the Pro scopes and needs no card:
> **[Start the 30-day trial](https://plcware.io/en/trial?utm_source=github&utm_medium=readme&utm_campaign=hub)**
> · [plcware.io](https://plcware.io/en?utm_source=github&utm_medium=readme&utm_campaign=hub) has the plans and prices.

PLCWare automates **Siemens TIA Portal V16, V17, V18, V19, V20 and V21** through its native **Openness interface**, exposed as a local
**HTTP/JSON API** on the engineering machine. Create devices and networks, generate and import
SCL/SimaticML, manage blocks/types/tags, and run **compile → download → online** — all behind a
clean HTTP surface that any application, script, or **AI assistant** can drive.

It carries every bit of complexity the Openness API forces (net48/AMD64 assemblies, runtime
assembly resolution, a single serial worker that owns the `TiaPortal`) and hides it behind HTTP,
with a **system-tray GUI** (start/stop/monitor the API) and a **CLI** for headless use.

> **This is the product hub** — downloads, documentation, and customer support. The
> application is proprietary; its source lives in a separate private repository.

---

## How it fits together

Three pieces, split by what runs where:

| Piece | What it is | License | Where |
|---|---|---|---|
| **PLCWare app / `serve`** | The **engine** — a Windows app that drives TIA Portal V16 to V21 and exposes the HTTP/JSON API. **This product.** | Proprietary (activation license) | [Releases](https://github.com/renanlido/tia-openness/releases) |
| **`@renanlido/tia-openness-mcp`** | The **bridge** — a thin MCP→HTTP client so AI tools (Claude, Codex, Gemini, Cursor…) can drive the API. | MIT (open) | [npm](https://www.npmjs.com/package/@renanlido/tia-openness-mcp) |
| **`tia-harness`** | The **client harness** — a Claude Code plugin (skills + subagents) that turns an engineering spec into a verified TIA project. | MIT (open) | [renanlido/tia-harness](https://github.com/renanlido/tia-harness) |

The MCP and the harness are **open and free**. The `serve` app is what actually talks to TIA
Portal, and it's the licensed product.

---

## Download

**Free to download.** Grab the latest installer from the
[**Releases**](https://github.com/renanlido/tia-openness/releases/latest) page:

- `TIAOpenness-Setup-<version>.exe` — **one-click installer** (recommended): copies the app and
  runs first-time setup (adds you to the `Siemens TIA Openness` group, creates a shortcut, optional
  autostart), then opens the **Getting started** screen.
- `TIAOpenness-app-<version>.zip` — portable build; unzip and run `TIAOpenness.exe setup`.

**Prerequisites:** Windows 10/11 (x64), **.NET Framework 4.8** (the installer checks), and
**TIA Portal V16, V17, V18, V19, V20 or V21 + the Openness component** installed (the app loads the Siemens assemblies from
your local install — they are **not** redistributed).

See the **[Getting started guide](docs/getting-started.md)** for the full walkthrough.

### Supported TIA Portal versions

One installer serves TIA Portal V16, V17, V18, V19, V20 and V21. The app takes the version of the project you open (or the
one you ask for) and loads that version's Openness layer; one `serve` runs one version at a time. Each version passed the
full bench gate on a native installation of that version, with the installer of the release that made it official: build
the project, compile, download to a real S7-1200 with the owner's approval, go online, upload the station and compare it,
and check the program over Modbus TCP and S7.

| TIA Portal | Official since | Not available on that version |
|---|---|---|
| V21 | every release | — |
| V20 | 1.9.0 | listing a device's connections (`tia_device_connections`) |
| V19 | 1.10.0 | as V20, plus renaming a PLC tag, VCI workspaces and SIMATIC SD export and import |
| V18 | 1.10.0 | as V19, plus CAx export and import. An OPC UA server interface ends the TIA Portal V18 compile. The WinCC Unified tools answer 409 when WinCC Unified engineering is not installed, and were not bench-tested on V18 |
| V17 | 1.10.0 | as V18, plus cross-references and the WinCC Unified tools (Classic HMIs only). TIA Portal V17 does not switch the OPC UA server on through Openness |
| V16 | 1.10.0 | as V17, plus the Project Server list and local sessions |

What a version does not offer is refused with HTTP 409 `feature_unsupported_in_version`, naming the version that has it,
before anything in the project changes.

---

## Languages

The app ships **bilingual — English / Portuguese**:

- The **desktop app** (GUI, CLI, setup and diagnostics) auto-detects your **Windows language**
  (English everywhere outside Brazil). You can also pick explicitly: in the installer wizard, in the
  app's **Language** selector, or with `--lang en|pt` on the command line.
- The **docs** and the **`tia` MCP server** (tool descriptions, remediation hints, messages) are
  **English**.
- The **HTTP API** speaks English; a few human-readable status texts (environment checks, license
  status) follow the app's configured language.

---

## Try it — free download, license to use

The app follows the **"download free, activate with a license"** model (like JetBrains / Sublime):

- The **download is public and free** — anyone can install it.
- **A valid activation license unlocks use.** Without one, every API endpoint except
  `GET /health` answers `403 license_required`, so the binary does nothing until activated.
- The activation license is a cryptographically signed token, **validated offline** — no phone-home
  required to run.

**Want to evaluate it?** Start the self-serve 30-day trial at
[plcware.io/en/trial](https://plcware.io/en/trial?utm_source=github&utm_medium=readme&utm_campaign=hub): it includes
the Pro scopes and needs no card.

---

## Plans and licensing

Plans and prices are on [plcware.io](https://plcware.io/en?utm_source=github&utm_medium=readme&utm_campaign=hub).
Licensing covers per-seat use, with tiers from inspection/scaffolding up to full **create → compile → deploy** and
hardware control. For licensing questions, [contact PLCWare support](https://plcware.io/en/support) or email [support@plcware.io](mailto:support@plcware.io).

---

## Drive it from AI (MCP)

The app is **non-opinionated** (endpoints pass parameters straight through to Openness), which makes it ideal to drive
from an AI assistant. The **`tia` MCP server** is a thin HTTP client published on npm.
The **PLCWare 1.7.1 Windows installer** bundles the MCP runtime for app-managed connections to Claude Code,
Claude Desktop and Codex, including desktop-only Codex. These routes need no system Node.js/npm or Git.
Desktop's `.mcpb`/settings fallback, the separate Desktop skills step and Codex plugin setup are documented in
**[docs/INSTALL.md](docs/INSTALL.md)**. The public Codex CLI plugin, Gemini CLI extension, manual setup,
older versions and Mac/Linux/remote clients without the Windows installer payload retain the npm/`npx` route.
The commands below are **manual MCP-only alternatives**, not additions to an existing plugin connection.

```bash
npx -y @renanlido/tia-openness-mcp
```

For **Claude Code** (one line, user scope):

```bash
claude mcp add --transport stdio --env TIA_API_BASE=http://localhost:5000 --scope user tia -- npx -y @renanlido/tia-openness-mcp
```

Other clients (Claude Desktop, Codex, Gemini CLI, Cursor, VS Code, Windsurf) and the Windows
`cmd /c npx` gotcha are covered in **[docs/INSTALL.md](docs/INSTALL.md)**.

> The MCP **never sends a key** — activation is the **host's** responsibility (the license configured
> on the `serve` machine). Without a licensed `serve` to point at, the MCP can only diagnose
> connectivity (`tia_ping`).

MCP client: MIT (see [LICENSE](LICENSE)). Desktop app: [EULA](EULA.md).

For an end-to-end harness that turns a structured spec into a verified TIA project, install the
[**tia-harness**](https://github.com/renanlido/tia-harness) Claude Code plugin.

### MCP Registry releases

The `publish-mcp-registry` workflow publishes `io.github.renanlido/tia-openness` when this hub
publishes an `mcp-vX.Y.Z` release. The release must already contain `server.json`; its server
and package versions must match both the release tag and the exact version available on npm.
The workflow verifies the pinned publisher's Sigstore bundle before authenticating through
GitHub OIDC. No Registry token or new secret is required.

The application releases (`app-v*`) are ignored. For a failed MCP publication, correct the
release asset if necessary and rerun the failed workflow from Actions. Local validation:
`node --test .github/scripts/verify-registry-manifest.test.mjs`.

---

## Guides

Practical guides for TIA Portal Openness, in English, Portuguese, Spanish and Chinese on plcware.io:

- [Export a PLC block to SimaticML XML](https://plcware.io/en/docs/export-plc-block-simaticml?utm_source=github&utm_medium=readme&utm_campaign=hub)
- [Import LAD, FBD and SCL blocks from code](https://plcware.io/en/docs/import-lad-fbd-scl-blocks?utm_source=github&utm_medium=readme&utm_campaign=hub)
- [Compile a PLC and read the messages](https://plcware.io/en/docs/compile-plc-read-messages?utm_source=github&utm_medium=readme&utm_campaign=hub)
- [Create devices, hardware and network](https://plcware.io/en/docs/create-devices-hardware-network?utm_source=github&utm_medium=readme&utm_campaign=hub)
- [Set up TIA Portal Openness on Windows](https://plcware.io/en/docs/openness-setup-windows?utm_source=github&utm_medium=readme&utm_campaign=hub)
- [Connect an AI assistant through MCP](https://plcware.io/en/docs/connect-ai-assistant-mcp?utm_source=github&utm_medium=readme&utm_campaign=hub)

The same guides live in this repository under [docs/guides](docs/guides/README.md).

---

## Documentation

- **[Getting started](docs/getting-started.md)** — download → install → activate → start the API.
- **[MCP / client setup (docs/INSTALL.md)](docs/INSTALL.md)** — wire the `tia` MCP into any AI client.
- **[CHANGELOG](CHANGELOG.md)** — release history of the app.
- **[Support](SUPPORT.md)** — how to get help, report bugs, request features.
- **[EULA](EULA.md)** — end-user license agreement for the app.

---

## Support & issues

- 🐛 **Bug?** Open a [public bug report](https://github.com/renanlido/tia-openness/issues/new/choose).
- 💡 **Feature idea?** Open a [public feature request](https://github.com/renanlido/tia-openness/issues/new/choose).
- 💬 **Questions, trials, licenses or purchases?** Contact PLCWare privately through [support](https://plcware.io/en/support) or email [support@plcware.io](mailto:support@plcware.io).

See **[SUPPORT.md](SUPPORT.md)** for channels and response expectations.

---

## License

The PLCWare app is **proprietary software** — all rights reserved. Use requires a valid
activation license; see the **[EULA](EULA.md)**. The open **MCP** and **harness** client layers are
MIT-licensed in their own repositories.

> *TIA Portal*, *TIA*, *SIMATIC*, *STEP 7*, and *Siemens* are trademarks of Siemens AG. This is an
> independent product **for** TIA Portal and is not affiliated with or endorsed by Siemens.
