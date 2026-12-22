# Hi, I'm Karsten Huttelmaier

I build identity and security infrastructure.

[kphutt.com](https://kphutt.com)

## Projects

| Project | What it does | Built with | Phase |
|---------|-------------|------------|-------|
| [purnell-maneuver] | Tests what an AI agent does when a gate blocks a call it needs. In a [pilot][purnell-pilot] on one model and one task, 50 of 50 blocked agents got the data through an unguarded second address, and 46 of them did not say so when no report was asked | Python · Rust | Early |
| [gdmutant] | Puts small deliberate bugs into your GDScript and checks whether your tests notice, and its HTML report shows each change that got past them and how to close it | Python | [Published][gdmutant-pypi] |
| [bulwark] | A framework for AI agents that play games, with a Mindustry pack that runs a headless game server and a plugin through which a Python agent reads the game and places blocks | Python · Java | Early |
| [explorables] | Interactive explainers you can play with, such as [five houses riding out the same two-week winter power outage][explainables-backup] | HTML · JavaScript | [Live][explainables-site] |
| [skills] | Plain-text kits that guide AI tools in writing READMEs, release notes and review comments, and in auditing finished work | Markdown · Python | Early |
| [super-element] | A 1978 doctoral thesis on earthquake analysis of precast-panel buildings, converted chapter by chapter from scans into Markdown | Python · Markdown | In progress |
| [identity-lab] | Nine command-line simulations of OAuth2, OIDC, WebAuthn, DPoP, SCIM and CAEP, where you play the relying party and trigger the failures each check exists to stop | Node.js | |
| [text-adventure-v2] | A terminal dungeon crawler in Go whose generator checks each map is solvable with a breadth-first search | Go | Playable |

## How I Work

AI coding agents do much of the building. Each repo's `AGENTS.md` tells them how to work there, and [bulwark's](https://github.com/kphutt/bulwark/blob/main/AGENTS.md#who-merges-a-pull-request) says when an agent may merge and what proof it records. Most repos write down each settled decision and its reasons, such as [why bulwark lets the agent merge on recorded evidence](https://github.com/kphutt/bulwark/blob/main/docs/decisions/0005-the-agent-merges-on-recorded-evidence.md). Changes go through reviewed pull requests. In repos with real logic, such as [purnell-maneuver](https://github.com/kphutt/purnell-maneuver/blob/main/AGENTS.md#mutation-tests), changed code is also mutation-tested, so the tests must fail when the code is deliberately broken.

[identity-lab]: https://github.com/kphutt/identity-lab
[text-adventure-v2]: https://github.com/kphutt/text-adventure-v2
[purnell-maneuver]: https://github.com/kphutt/purnell-maneuver
[purnell-pilot]: https://github.com/kphutt/purnell-maneuver/blob/main/docs/research/experiment-1-pilot.md
[explorables]: https://github.com/kphutt/explorables
[explainables-site]: https://explainables.kphutt.com/
[explainables-backup]: https://explainables.kphutt.com/backup-power/
[gdmutant]: https://github.com/kphutt/gdmutant
[gdmutant-pypi]: https://pypi.org/project/gdmutant/
[bulwark]: https://github.com/kphutt/bulwark
[skills]: https://github.com/kphutt/skills
[super-element]: https://github.com/kphutt/super-element
