---
type: adr
subject: Linux Hello's packages come from an apt repository of its own, with its own signing key, filled only from certified releases
artifact: adr
status: accepted
owner: "@atterdag"
concepts: [packaging, apt, release, signing-key, supply-chain]
tags: [adr, release, packaging, security]
sources: ["0006-attested-quality-gates-and-releases.md", "0022-crate-and-package-names.md", "0032-lead-merges-maintainer-certifies-after-review.md", "https://github.com/LinuxHello/linux-hello/issues/781", "https://github.com/LinuxHello/linux-hello/issues/782", "https://github.com/LinuxHello/linux-hello/issues/783"]
date: 2026-12-29
---

# ADR-0037: The packages come from a repository of our own, filled from releases

## Status

Accepted, 2026-12-29, on the maintainer's decision the same day (option A of [linux-hello#783](https://github.com/LinuxHello/linux-hello/issues/783)). The place, the project's own site and no separate Git repository, is the maintainer's remark of 2026-12-27 on the same issue. Nothing is published before the first release.

**What exists today** (2026-12-30), in [linux-hello](https://github.com/LinuxHello/linux-hello/tree/main/packaging): a script that builds and signs the repository, a script that builds the package `linuxhello-archive-keyring`, and the script for the one-command installation. They are tested with keys made for the test, and the installation script only with stand-ins for `apt` and `sudo`. The real key, the release workflow and the part of the site that serves the packages do not exist yet ([linux-hello#781](https://github.com/LinuxHello/linux-hello/issues/781)).

## Context

Today people build Linux Hello's Debian packages on their own computer. That suits testers and nobody else. Until a distribution ships Linux Hello, people need a place from which `apt`, Ubuntu's package tool, installs it and brings updates.

Such a place is a *package repository*: files on a web server, with a list that is signed with a key. Every user's computer stores the address and the key. Whoever holds the key can install software as root on all of these computers. Changing the address or the key later means that every user has to change something.

## Options

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. A repository of our own, filled from releases** (chosen) | Users trust a key that signs Linux Hello only; the project can be handed over with it | One more key to make and keep |
| B. The maintainer's existing repository for other products | Works soonest | One key for everything; moving out later is hard |
| C. A repository of our own, filled from every green `main` | Testers get each fix at once | Code that nobody has certified reaches users as an update |

## Decision

1. **Address:** `https://eggkeep.github.io/eggkeep/apt/` (until the renaming of 2026-12-30, [ADR-0038](0038-project-name-eggkeep.md): `https://linuxhello.github.io/linux-hello/apt/`), a part of the site that `linux-hello` publishes already. There is no separate Git repository for it.
2. **Contents:** the packages of the releases, for each supported Ubuntu release apart, because they differ. A release exists only after the maintainer has certified the code (ADR-0032) and made the tag (ADR-0006). Nothing from `main` alone gets in.
3. **Key:** a new one that signs this repository and nothing else. The maintainer makes it and keeps the main key offline. The release workflow holds only a signing subkey, which can be replaced. No agent ever sees either.
4. **When it is signed:** once for each release, in the release workflow, which attaches the finished repository to the release. The site only unpacks the newest one. So a push to `main` never comes near the key.
5. **A package `linuxhello-archive-keyring`** brings the key and the address to the user's computer and can replace the key later. The key is accepted for this address only (`Signed-By`), not for other sources.
6. **The packages stay downloadable from the release,** with checksums and provenance as the other files.

## Consequences

**Easier:** people install and update with `apt`; the one-command installation (linux-hello#782) can build on it.

**Harder:**

- The maintainer has a key to make, to back up and to renew. If the main key is lost, every user has to change their setup once.
- The address contains the name of the site's host. Moving to a domain of the project's own later needs a redirect that stays.
- The release workflow, which only the maintainer changes, gets more to do.

**Before the first release:** linux-hello#349, because until then a release tag can skip the quality gate.
