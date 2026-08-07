# Project notes for agents

Deliberate decisions in this repo - do NOT silently revert them:

- This repository is Vic Shih's personalized fork of `kunchenguid/dotfiles`; its intended GitHub remote is `git@github.com:vic0103520/dotfiles.git`. Personalization lives in the Nix configuration: `flake.nix` selects the `zyshih` macOS account, `home.nix` declares Vic's Git identity and per-device SSH signing-key path, and `configuration.nix` declares Vic's system and Homebrew choices.
- Keep README.md as the upstream-facing documentation. Its upstream clone URL, `kunchen` personalization example, generic Git-identity guidance, walkthrough, and `kunchenguid` package-owner references are intentionally unchanged; do not "fix" them to match this fork's local values.
- `homebrew.onActivation.cleanup = "zap"` in `configuration.nix` is intentional. It forces the good habit of declaring every Homebrew package in the Nix config instead of installing things ad-hoc, which keeps the machine reproducible. Do not soften it to `uninstall` or `none`. Users are warned about its effect in README.md; this note is for anyone tempted to change the setting itself.
- Never commit `.no-mistakes/` validation evidence to this public repo. `.no-mistakes/` is gitignored; if a validation pipeline stages evidence into a branch, drop it before merging.

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
