# Overseer mod for Ponytail (unofficial)

[Ponytail](https://github.com/DietrichGebert/ponytail) is a separate project by DietrichGebert. This mod connects it to [Overseer](https://beelol.github.io/overseer-site/), a Mac app for running coding agents. The mod is not made, endorsed by or affiliated with that project.

Ponytail tells an agent to work like a lazy senior developer: find everything the change must reach, then make the smallest change that fully works. This mod is a recipe that reads Ponytail's own files, unchanged, at the pinned commit in `mod.toml` (release v5.3.3). This repository holds only the recipe.

## Install

1. Open the Mods menu in Overseer and choose **Install from GitHub…**.
2. Enter `github.com/beelol/overseer-mod-ponytail@v1`.
3. Review the files and install. The mod starts off; turn on its switch for all agents, one repository or one agent.

To stop it, turn the same switch off. Both switching on and switching off take effect on the agent's next turn.

## What reaches the agent

* **Rules, every turn.** Ponytail's compact rules file (`.agents/rules/ponytail.md`, 2,623 bytes).
* **Skills, on demand.** `ponytail` (its levels: lite, full and ultra), `ponytail-review`, `ponytail-audit`, `ponytail-debt` and `ponytail-gain`. The agent sees their names and descriptions and reads a skill when it is needed.

| Harness | Rules | Skills |
| --- | --- | --- |
| Claude Code | Added to the system prompt each turn | A private plugin: `/ponytail:ponytail-review` and so on |
| Codex | Developer instructions when the thread starts, sent again only when the mods' text changes | Private skill folder: `$ponytail:ponytail-review` and so on |
| OpenCode | Before each message | Private skill folder, by name |

Other harnesses get neither part, and neither does a run that Overseer starts on a local model it picks.

The rules are about code, not prose, so the mod works alongside a style mod such as Clear prose or Caveman.

## Good to know

* Do not also install Ponytail's own plugin or skills in Codex or OpenCode. Overseer refuses to start an agent that would have two skills with the same name.
* Overseer's switch decides whether the rules apply. Telling an agent "stop ponytail" does not turn the mod off.
* Not used: Ponytail's own plugin, with its hooks, level settings and status band. The `ponytail-help` skill describes that plugin, so it is installed with the `skills` folder but never handed to an agent.

## License

Licensed under either of:

* MIT License ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)
* Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)

at your option. Copyright (c) 2026 STATION 42 INTERACTIVE LLC.

This repository holds no upstream files. Overseer reads the rules file, the `skills` folder and `LICENSE` from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) at the commit in `mod.toml`. They are Copyright (c) 2026 DietrichGebert under the MIT License, which is installed with them.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions. Each commit carries a DCO `Signed-off-by:` line; see [CONTRIBUTING.md](CONTRIBUTING.md).
