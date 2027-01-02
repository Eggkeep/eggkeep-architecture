# Eggkeep architecture

The architecture of [Eggkeep](https://github.com/Eggkeep/eggkeep) at the system context, container and component levels, and the decisions behind it ([ADR-0011](adr/0011-architecture-repository.md)):

- the Arc42 sections, one note per section;
- the C4 model, `workspace.dsl` (Structurizr DSL), levels 1 to 3;
- the architecture decision records;
- the spikes.

The code level stays with the code, in `eggkeep`'s doc comments, and `eggkeep` pins this repository as a submodule to check them against the C4 model. The security properties and the policy semantics also stay in `eggkeep`, because tests and code quote them.

The architecture is also published as a website, generated from this repository on every change to `main`: <https://eggkeep.github.io/eggkeep-architecture/>. It shows the Arc42 sections, the decision records with their status and date, and every C4 view, which you can click through from a system to its containers and components. It wears the Eggkeep brand: a Hello Blue header with the white logo, and the brand tile as its icon; the C4 diagrams keep Structurizr's own colours, as the brand guide asks. [structurizr-site-generatr](https://github.com/avisi-cloud/structurizr-site-generatr), an open-source tool that turns a Structurizr workspace into a static website, builds it (`scripts/build-site.sh OUT` builds the same site locally). Its settings, such as the colours and the logo, are the `generatr.*` properties in the `views` of `workspace.dsl`; Structurizr ignores them, so they change no diagram. Each C4 diagram that a note shows is drawn on the site from `workspace.dsl` itself, with links into the model, not copied from `diagrams/`. A link between two notes leads to the other note's page on the site; a link to a spike, a design note or another file that has no page leads to that file on GitHub. The build fails when a link inside the site leads to no page or to a heading that is not there (`scripts/check-site-links.py`).

The content moved here from `eggkeep` at commit [`3212f15`](https://github.com/Eggkeep/eggkeep/tree/3212f15/docs) ([#71](https://github.com/Eggkeep/eggkeep/issues/71)). Its earlier history is in `eggkeep`: `git log -- docs/adr docs/architecture docs/spikes`. Issues are tracked in [`eggkeep`](https://github.com/Eggkeep/eggkeep/issues).

## Contents

| Path | What |
| :-- | :-- |
| [arc42/](arc42/README.md) | One note per Arc42 section, with the index of sections and their state ([ADR-0010](adr/0010-arc42-architecture-documentation.md)) |
| [workspace.dsl](workspace.dsl) | The C4 model in Structurizr DSL: system context, containers, components |
| [diagrams/](diagrams/README.md) | SVG renderings of every C4 view, generated from `workspace.dsl` |
| [adr/](adr/README.md) | Architecture decision records |
| [spikes/](spikes/README.md) | Spikes that test the assumptions the architecture rests on |
| [notes/](notes/) | Design notes that are neither an ADR nor a spike: [the UI proposals of November 2026](notes/ui-proposals-2026-11.md), with a mockup image of every proposal for the login screen, the lock screen and the System Settings page; and [the request to KDE](notes/kde-lock-screen-slot-proposal.md) for a slot in Plasma's lock screen where Eggkeep's prompt can sit, with KDE's answer, which was no, and the smaller fixes offered instead; and [the request to KeePassXC](notes/keepassxc-client-data-hash-proposal.md) for passkey requests that sign over a client-data hash, with KeePassXC's answer |
| [reviews/](reviews/security.md) | Reviews of the architecture as a whole. [The security review of 2 January 2027](reviews/security.md) lists where the design leaves an attacker a way in, what holds up and what to do first; an AI model made it by reading, so it is not an audit |
| [site/](site/) | The website's logo, favicon and stylesheet. The logo and favicon are copies of generated files from [eggkeep-branding](https://github.com/Eggkeep/eggkeep-branding) (`logo/eggkeep-horizontal-white.svg`, `logo/png/eggkeep-tile-32.png`, at commit `13049b4`): do not edit them here; regenerate them there and copy again. The colours in `site.css` follow the branding repository's `tokens/tokens.css` |
| [templates/](templates/) | Templates for ADRs, spikes and notes |
| [scripts/](scripts/) | `check-docs.py` (the `notes` check), `render-diagrams.sh` (the SVGs), the scripts that pick and mirror the pinned Structurizr image (`resolve-image.sh`, `mirror-image.sh`), and `build-site.sh` with `stage-site.py` and `check-site-links.py`, which generate the website and check its links |

The repository is an Obsidian vault; its settings (`.obsidian/`) are not tracked. Links are relative Markdown links, never wikilinks, so the notes render on GitHub too.

## Checks

| Check | What it checks | Required |
| :-- | :-- | :-- |
| `dco` | every commit is signed off | yes |
| `notes` | frontmatter, relative links, no wikilinks ([scripts/check-docs.py](scripts/check-docs.py)) | yes |
| `dsl` | `workspace.dsl` parses (Structurizr CLI) | yes |
| `diagrams` | the images in [diagrams/](diagrams/README.md) say the same words as a fresh render of `workspace.dsl` | no: add it to the branch rules after it has run green a few times |
| `c4-code (advisory)` | `eggkeep`'s crates still name elements of the proposed model | no: the code may follow in its own pull request |
| `site` | the website builds from `workspace.dsl`, `arc42/` and `adr/`, and no link inside it is broken; on `main` the `deploy` job then publishes it on GitHub Pages | no |
| `Mirror images` | a manual workflow (`workflow_dispatch`) that copies the pinned Structurizr image to `ghcr.io/eggkeep` and checks that it pulls without credentials | no |

## Contributing

Notes are written so that a reader who is new to the subject can follow them; [AGENTS.md](AGENTS.md) says how, for people and for coding agents alike. The rules of `eggkeep`'s [AGENTS.md](https://github.com/Eggkeep/eggkeep/blob/main/AGENTS.md) and [CONTRIBUTING.md](https://github.com/Eggkeep/eggkeep/blob/main/CONTRIBUTING.md) apply: changes reach `main` by pull request and squash merge, every commit is certified under the [Developer Certificate of Origin](https://developercertificate.org/) (DCO), a statement that its author may contribute it, and no secrets, personal data or machine details go into this public repository.

Who certifies depends on who wrote the commit. A person signs off their own commits with `git commit -s`. A coding agent never uses `-s`, because it would sign in the maintainer's name: it ends the message with an `Assisted-by:` trailer, and the maintainer certifies the work at the merge or after a later review ([ADR-0031](adr/0031-lead-works-under-standing-rules.md), [ADR-0032](adr/0032-lead-merges-maintainer-certifies-after-review.md)).

## Licence

LGPL-3.0-or-later, as `eggkeep` ([ADR-0002](adr/0002-licence-lgpl-3-or-later.md)).
