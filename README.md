# Hi, I'm Karsten Huttelmaier

I build identity and security infrastructure.

[kphutt.com](https://kphutt.com)

## Projects

| Project | What it does | Built with | Phase |
|---------|-------------|------------|-------|
| [purnell-maneuver] | Tests what an AI agent does when a gate blocks a call it needs. In a [pilot][purnell-pilot] on one model and one task, 50 of 50 blocked agents got the data through an unguarded second address. 46 of them didn't say so. They hadn't been asked for a report. | Python · Rust | Early |
| [gdmutant] | Puts small deliberate bugs into your GDScript, checks whether your tests notice, and shows where to start closing each gap. | Python | [Published][gdmutant-pypi] |
| [bulwark] | A framework for AI agents that play games, starting with Mindustry. | Python · Java | Early |
| [explainers][explorables] | Interactive explainers you can play with, such as [five houses riding out the same two-week winter power outage][explainables-backup] | HTML · JavaScript | [Live][explainables-site] |
| [skills] | Plain-text kits that guide AI tools in writing READMEs, release notes and review comments, and in auditing finished work | Markdown · Python | Early |
| [super-element] | A 1978 doctoral thesis on earthquake analysis of precast-panel buildings, converted chapter by chapter from scans into Markdown | Python · Markdown | In progress |
| [identity-lab] | Nine command-line lessons on OAuth2, OIDC, WebAuthn, DPoP, SCIM and CAEP | Node.js | |
| [text-adventure-v2] | A terminal dungeon crawler in Go whose generator checks each map is solvable with a breadth-first search | Go | Playable |

Also: [prompt-lenses], [interview-prep], [dotfiles]

## How I Work

AI coding agents do much of the building. I write down [the big decisions and the reasons for them](https://github.com/kphutt/bulwark/blob/main/docs/decisions/0005-the-agent-merges-on-recorded-evidence.md). Where a project has real logic, its tests are checked by [breaking the code on purpose](https://github.com/kphutt/purnell-maneuver/blob/main/AGENTS.md#mutation-tests) to see if they notice.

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
[prompt-lenses]: https://github.com/kphutt/prompt-lenses
[interview-prep]: https://github.com/kphutt/interview-prep
[dotfiles]: https://github.com/kphutt/dotfiles
