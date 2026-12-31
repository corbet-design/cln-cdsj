# cdsj: design, journeys

**The paths a person takes through interfaces and content.**

| | |
|---|---|
| Family | `cds` (content design system): what is made to last and what generators draw from (`cds/docs/CONCEPT.md`) |
| Letter | `j`, journeys |
| Belongs here | designed journeys: where a person starts, what happens in which order, what choices and exits exist, and what they think and feel along the way |
| Serves | product interfaces (`cdsu`), funnels (`cgsj`), software demos (`cgsu`), and generated web flows (`cgsw`) |
| Border | not how a single screen looks or behaves (`cdsu`); not page layout (`cdsp`) or web design layouts (`cdsw`); not the structure of a single work (`cdso`) or the story told (`cdss`); not wording (`cdst`) or generated funnels (`cgsj`) |

## Layout

| Path | Holds |
|---|---|
| [`form.toml`](form.toml) | what can be decided (`shape = "parts"`) |
| [`guide.md`](guide.md) | how to describe a journey well, and where the form comes from |
| [`entries/`](entries/) | one folder per entry (`entry.toml`, `words.md`, `examples/`); nested folders are sublevels (none yet: names are the project owner's) |
| [`shared/`](shared/) | descriptions combined onto any entry (none yet) |

The shared layout and improvement loop live in `cds` (`cds/docs/LAYOUT.md`, `cds/docs/LOOP.md`).

`cds check .` checks this repository; `cds` comes from <https://git.corbet.ch/corbet-design/cln-cds>.
