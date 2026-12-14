# scrim extension for Gemini CLI

[scrim](https://github.com/Heliopsy/scrim) keeps secret values out of what coding agents send to
model providers. This extension adds scrim's tool-call hook (`BeforeTool`) and MCP server to Gemini
CLI: tool calls are checked against scrim's tool rules before they run, and the agent gets scrim's
secret tools, which work with references and placeholders and never return a value. Tool results
and prompts are not redacted by hooks in Gemini CLI; run `scrim run gemini` for full request
redaction.

## Install

The extension needs the `scrim` binary on `PATH` and a running scrim (`scrim install --user`); see
scrim's [install guide](https://github.com/Heliopsy/scrim/blob/main/docs/install.md). It needs a
scrim release with `scrim mcp --plugin` and `scrim hooks run --plugin`, which scrim 3.1.0 does not
have yet; the first release that does will be the first tagged release here. With an older binary,
or none, the hook lets every call through and the session starts with a notice saying why.

```sh
gemini extensions install https://github.com/Heliopsy/scrim-gemini
```

The hook stands down where `scrim install --hooks` installed the same hook, and under `scrim run`
the session's own `scrim` MCP server is used. Gemini CLI never passes variables named like `*TOKEN*`
to an extension, so the extension declares no settings and needs no token. Details:
[docs/agent-plugins.md](https://github.com/Heliopsy/scrim/blob/main/docs/agent-plugins.md).

## How it is updated

The extension is developed in the scrim repository, in `integrations/gemini-extension`, and
released with scrim: for each scrim release, that directory is copied to the root of this
repository and tagged with the `version` in `gemini-extension.json`, which matches the scrim
release. `gemini extensions update scrim` (or `--all`) installs the new version.

## Issues and contributing

File bugs, in the extension or in scrim, in the
[scrim repository](https://github.com/Heliopsy/scrim/issues). Changes go there too: see
[CONTRIBUTING.md](CONTRIBUTING.md). Contributions are accepted under scrim's
[Contributor License Agreement](https://github.com/Heliopsy/scrim/blob/main/CLA.md).
Vulnerabilities: see [SECURITY.md](SECURITY.md).

## Licence

[GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0-only), as scrim: this is scrim's code.
