---
type: adr
subject: The project is renamed from Linux Hello to Eggkeep before its first release
artifact: adr
status: accepted
owner: "@atterdag"
concepts: [naming, trademark, one-way-door, release, dbus]
tags: [adr, naming, one-way-door, release]
sources: ["https://github.com/Eggkeep/eggkeep/issues/938", "../spikes/0014-name-trademark-risk.md", "0012-dbus-names.md", "0022-crate-and-package-names.md", "0037-own-package-repository.md", "https://tmsearch.uspto.gov/", "https://www.linuxfoundation.org/legal/the-linux-mark", "https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general", "https://trademarks.justia.com/owners/keeper-security-inc-2849396"]
date: 2026-12-30
---

# ADR-0038: The project is renamed to Eggkeep before its first release

This note records the new name of the project that is called Linux Hello today. It explains why the present name is a risk, why the change is cheapest now, which names were weighed, and what a rename has to touch. It is not legal advice: nobody who worked on it is a lawyer.

## Status

Accepted, 2026-12-30: option A, decided by the maintainer on [eggkeep#938](https://github.com/Eggkeep/eggkeep/issues/938). The name is the maintainer's idea. One part is done: on the same day the maintainer renamed the project's organisation on GitHub, the account that owns its repositories, from `LinuxHello` to `Eggkeep`, and the repositories got the names in the table of point 4. The program, its packages and its D-Bus names keep their present names until the rename is carried out.

It supersedes [ADR-0022](0022-crate-and-package-names.md), which kept the present crate and package names until a review of the name, and it amends [ADR-0012](0012-dbus-names.md), which fixed the prefix of the project's D-Bus names. D-Bus is the message system through which programs on a Linux desktop talk to each other.

## Context

**What the project does.** It lets a person sign in to their Linux computer and to websites with a PIN, a finger or their face. For websites it uses *passkeys*, which are pairs of keys that replace passwords. A passkey of the usual kind is kept in the *Trusted Platform Module* (TPM), a chip that uses keys without ever handing them out ([glossary](../arc42/12-glossary.md)).

**The present name touches two trade marks.** A trade mark is a name that its owner has registered for a kind of goods, so that others do not use a confusingly similar one for the same kind.

- *WINDOWS HELLO* belongs to Microsoft and is registered for user authentication software, which is what this project makes. The project's own search ([spike 0014](../spikes/0014-name-trademark-risk.md), November 2026) found no registration of "Linux Hello", and called the risk of a complaint moderate, because both names consist of an operating system and the word "Hello".
- *Linux* belongs to Linus Torvalds. The Linux Foundation, which manages the mark, asks for a [sublicense](https://www.linuxfoundation.org/legal/the-linux-mark) from anybody who uses "Linux" as part of the name of a Linux-based software product. It is free, but it has to be applied for, and a line that names the owner has to be shown. Spike 0014 did not look at this. The project has no such sublicense today.

The name is also not unique. Several other projects on GitHub are called `linux-hello` and unlock a computer with the face.

**Why it has to be decided now.** There has been no release, so no user's computer depends on the name. After a release, the name is part of the packages people have installed, of the D-Bus names other programs call and of the folders that hold a person's data. Changing it then means migrating every installation. For that reason names are a *one-way door* in this project: a choice that needs a decision record because it cannot be taken back cheaply.

## Options

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. Rename to Eggkeep** (chosen) | Contains neither "Linux" nor "Hello"; tells what the TPM does; suits the penguin in the logo | Ends in "keep", close to the registered marks of the password manager Keeper; the double g before the k is easy to misspell |
| B. Keep Linux Hello, with a sublicense and a disclaimer | No work on the code; the name explains itself | The likeness to WINDOWS HELLO stays, and a complaint after a release would force the expensive rename |
| C. Rename to Waddlock (waddle and lock) | Short; no exact match found in the US register or in TMview, a search over the registers of the EU and many other countries | Says that something is locked, but not that the key stays in the device |
| D. Rename to Lychgate, the first fallback of spike 0014 | Already searched in November | An obscure word; a small project for emergency access to servers has since taken it on GitHub |

"TuxLock" was looked at too and dropped: a password manager for Linux and three small projects already use it.

## Decision

**The project is renamed to Eggkeep before its first release.**

1. **The idea behind the name.** A penguin guards its egg, and the TPM guards the key. A *keep* is also the strongest tower of a castle. The penguin of the logo stays. It is not called Tux, which is the name of the Linux mascot.
2. **What the project may say about it.** "Your keys never leave the nest" is true for passkeys kept in the TPM, and is used only for them. It is not true for the passkeys that a person chooses to make copyable. Those are kept in a database of the password manager KeePassXC ([ADR-0035](0035-portable-passkeys-in-a-separate-database.md)), and a text that uses the sentence says so.
3. **The spelling.** *Eggkeep* in prose and `eggkeep` in identifiers. "Linux" appears only to describe, as in "Eggkeep signs you in on Linux", with the line about the owner of the mark that the Linux Foundation asks for. The same page says that the project has no connection to Microsoft wherever it compares itself to Windows Hello.
4. **The technical names** follow one rule, `linuxhello` becomes `eggkeep`:

   | Kind of name | Today | After the rename |
   | :-- | :-- | :-- |
   | GitHub organisation | `LinuxHello` until 2026-12-30 | `Eggkeep`, done |
   | Repositories | `linux-hello`, `linux-hello-architecture`, `linux-hello-branding`, `linux-hello-workstation` until 2026-12-30 | `eggkeep`, `eggkeep-architecture`, `eggkeep-branding`, `eggkeep-workstation`, done |
   | Website | `linuxhello.github.io` until 2026-12-30 | `eggkeep.github.io`, done |
   | Prefix of the D-Bus names | `io.github.LinuxHello.` | `io.github.Eggkeep.` |
   | Crates, which are the parts of the Rust code | `linuxhello-agent`, `pam-linuxhello` | `eggkeep-agent`, `pam-eggkeep` |
   | Debian packages | `linuxhello`, `libpam-linuxhello` | `eggkeep`, `libpam-eggkeep` |
   | Folders on a computer | `/etc/linuxhello`, `/var/lib/linuxhello` | `/etc/eggkeep`, `/var/lib/eggkeep` |

5. **No attorney is asked.** ADR-0022 wanted a trade mark attorney's review before the first release. The maintainer decided on 2026-12-30 to do without it, because they consider the name safe for an open-source project. The rename can therefore start at once. The table of checks below shows what nobody has looked at, and the project accepts that risk.
6. **No migration is built.** Only test installations exist. They remove the old packages and set up the PIN, the fingers, the face and the passkeys again. Whoever tests with a passkey on a real website first adds another way to sign in there.
7. **Old records stay as they are.** Accepted decision records, spikes and the published security review keep the name they were written with, and their index says so.
8. **What stays from ADR-0022.** Nothing is published to crates.io, the public registry of Rust packages, in version 1.0: every crate keeps `publish = false`, and Linux distributions build from the source release. Publishing a crate later needs a decision record of its own.

## What was checked, and what was not

All checks were made on 2026-12-30.

| Question | Result |
| :-- | :-- |
| US trade mark register, exact words "eggkeep" and "eggkeeper" | No record. The same search found a mark that was known to be there, so it worked |
| TMview, for the EU and other countries | **Not checked for Eggkeep.** The site stopped answering |
| The brand database of the World Intellectual Property Organization (WIPO), for international marks | **Not checked** |
| Names that sound or look alike | **Not checked**, except for the one below |
| KEEPER | Registered in the US by Keeper Security, Inc. for its password manager, with several marks that begin with that word. A web search found no report that the company objected to a name with "keep" in it, which does not prove that it would not |
| Software with the exact name | None found by a web search or on GitHub. The nearest is EggKeeper, an Android diary for people who keep chickens |
| crates.io, PyPI and npm, the registries for Rust, Python and JavaScript packages | `eggkeep` is free on all three |
| The GitHub organisation `Eggkeep` | Belongs to the project since 2026-12-30 |

## Consequences

**Easier:**

- The two known conflicts go away, and, as this project reads the Linux Foundation's rules, no sublicense is needed, because "Linux" is then no part of the name.
- The name explains the most important promise of the project, that a key stays in the device, to a person who has never heard of a TPM.
- People who search for the name find this project and not one of the others called `linux-hello`.

**Harder:**

- **The change is wide.** Lines that contain the present name were counted on `main`: about 3,900 in 442 files of `linux-hello`, 1,500 in 118 files of this repository, 990 in 143 files of the maintainer's tools, and about 330 in the logo, homepage and organisation repositories. Most of it can be done by a script. Afterwards the packages have to be built and tested again in virtual machines, together with the AppArmor profiles, which are the rules that limit what each program of the project may do and which contain its name.
- **Existing passkeys of testers stop working,** because the identifier of a passkey is checked with a label that contains the present name.
- **The addresses have changed already.** The address of the project's website contains the organisation's name, and so does the address of the package repository that [ADR-0037](0037-own-package-repository.md) plans. GitHub [forwards links to a repository](https://docs.github.com/en/organizations/managing-organization-settings/renaming-an-organization) after an organisation is renamed, but not links to a website. The project keeps the old organisation name for itself, as an empty organisation, because a new owner of it could put repositories of their own behind the old links. For the same reason no new repository gets one of the old names, neither there nor in `Eggkeep`.
- **The first release waits** for the rename.
- **A risk remains.** The owner of a similar mark, such as KEEPER, could still object. A second rename after a release would then cost what this one avoids: every installation would have to be migrated.

**Follow-up:** the word marks and the name in the brand guide, with the penguin unchanged; a check of where the picture of the penguin came from and whether the project may use it; the drawings and sections of this architecture documentation; then the code, the packages and the website, in that order.
