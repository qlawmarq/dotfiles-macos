# Codex CLI on macOS

Select the `codex` cask when applying the Homebrew module. Homebrew Bundle
installs and updates the CLI. The Codex module checks that the binary runs.

The shared template is `modules/common/codex/config.toml`. macOS adds a
notification sound when the user has no notification setting.

Run `bash modules/codex/apply.sh` to update the configuration. The module uses
`$CODEX_HOME/config.toml` (default `~/.codex/config.toml`) and keeps a private
copy of the previous file under `.dotfiles-backups/` before replacing it.
It preserves project trust, TUI preferences, and local MCP settings. The old
Azure provider and profile are removed. Codex selects its default model;
set `model` in a trusted project's `.codex/config.toml` for a project override.

Run `bash modules/codex/backup.sh` to export supported permission settings to the
template in the common submodule. Local credentials, paths, providers, and MCP configuration
stay in the user configuration.
