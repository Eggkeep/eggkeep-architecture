---
type: adr
subject: A small service of its own changes the login screen for the page in System Settings
artifact: adr
status: accepted
owner: "@atterdag"
concepts: [login-screen, system-settings, polkit, privilege-separation, one-way-door, dbus]
tags: [adr, login-screen, one-way-door, plasma]
sources: ["https://github.com/Eggkeep/eggkeep/issues/960", "https://github.com/Eggkeep/eggkeep/issues/790", "0012-dbus-names.md", "0016-prompt-hosts.md", "0026-clients-reach-the-agent-directly.md", "https://www.freedesktop.org/wiki/Software/AccountsService/"]
date: 2026-12-31
---

# ADR-0039: A small service of its own changes the login screen for the page in System Settings

## Status

Accepted, 2026-12-31, on the maintainer's decision the same day (option A on [eggkeep#961](https://github.com/Eggkeep/eggkeep/issues/961)). Decided, not yet built. The maintainer asked for the page the same day ([eggkeep#960](https://github.com/Eggkeep/eggkeep/issues/960)); this record says how it may change the computer.

## Context

Eggkeep has a login screen of its own, the screen a person sees after the computer starts. It takes the place of SDDM, the login screen of KDE, for whoever chooses it ([ADR-0016](0016-prompt-hosts.md), amendments of 2026-11-21 and 2026-12-31). Today it is turned on and off with a command in a terminal, and its look cannot be changed.

The maintainer wants a page named **Login page** among Eggkeep's pages in KDE's System Settings. It turns the login screen on and off, chooses its wallpaper, and chooses the picture of the person.

**What makes this hard.** The login screen belongs to everybody who uses the computer. Which one is shown stands in files that only root, the administrator account, may write, and the login screen can read a wallpaper only from a place that its own account `_greetd` can open, which a person's home directory is not. The settings page runs as the person. It may start no program, so it cannot run the command for the person ([ADR-0026](0026-clients-reach-the-agent-directly.md)). So something else has to act for it, after [polkit](../arc42/12-glossary.md#polkit), the service that asks for an administrator's password or PIN, has said yes.

**The person's picture needs none of this.** AccountsService, Ubuntu's own service for what the desktop knows about a person, keeps one picture per account in a place that every login screen can read. It lets each person change their own. KDE's page *Users* does it the same way.

## Options

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. A small service of its own**, started by the system bus when the page asks and ended when it is done (chosen) | It can do these few things and nothing else; it holds no secret; a fault in it cannot reach the PIN | One more program, and one more name on the system bus |
| B. The Agent does it | No new program and no new name | The Agent guards the PIN. It would get the right to change which program shows the login screen, a right that a fault in it could misuse |
| C. A helper made with KAuth, KDE's own way to do this | Less code of ours | It brings Qt and KDE's libraries into a program with root's rights, and works in KDE only |
| D. The page only shows the commands | Nothing new | Not what was asked for: people have to open a terminal |

## Decision

Option A.

1. **The service** is the program `eggkeep-login-settings` in the package `eggkeep-greeter`. On the system bus it is `io.github.Eggkeep.LoginScreen1`. The bus starts it when it is called, and it ends itself after a minute without a call. **It does not run as root** but as an account of its own, `eggkeep-login`. Root's part is two small units of [systemd](../arc42/12-glossary.md#systemd-systemd-service), `eggkeep-login-screen-on.service` and `eggkeep-login-screen-off.service`, which run fixed commands without any input. A polkit rule lets that account start these two and nothing else, as the Agent may start the passkey window ([ADR-0034](0034-prompt-ui-program.md)).
2. **It can do four things:** say what is set now, turn Eggkeep's login screen on or off with the same steps as `eggkeep-greetd switch` and `disable`, take a wallpaper, and take it away again. The first needs no permission. For the others polkit asks for an administrator, under one action named `io.github.Eggkeep.login-screen.change`.
3. **A wallpaper arrives as an open file, never as a name.** The page opens the picture with the person's own rights and hands the open file over, so the service cannot be made to read a file that the person may not read. It takes at most 20 MB, only PNG and JPEG by their first bytes, and copies it to one fixed place. It never decodes the picture. The login screen does that as `_greetd`, an account without rights.
4. **A change of the login screen takes effect at the next restart,** as with the command, and the page says so and names the way back.
5. **It is confined** by an AppArmor profile of its own, like Eggkeep's other services, and does not start without it.
6. **The person's picture** goes from the page straight to AccountsService. Eggkeep's service has no part in it.

## Consequences

**Easier.** Nobody needs a terminal to choose the login screen, and it can look like the person's own computer. An administrator can forbid the changes with one polkit rule. More settings of the login screen have a place to go.

**Harder.** One more program has to be reviewed, confined and tested on each release. Pictures that people choose are decoded at the login screen, before anybody has signed in; a fault in that code would run as `_greetd`, which may talk to the Agent as a login screen does. SDDM and other login screens carry the same risk.

**The door is one-way** for the name on the system bus and for the name of the polkit action: administrators write rules with them.
