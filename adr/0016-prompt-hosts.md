---
type: adr
subject: One shared prompt module; the lock screen uses the stock Face and Fingerprint services, SDDM gets an own theme
artifact: adr
status: accepted
owner: "@atterdag"
concepts: [plasma, sddm, kscreenlocker, qml, prompt]
tags: [adr, plasma, ux]
sources: ["../spikes/0009-plasma-prompt-component.md", "../spikes/0007-pam-dbus-method-state.md", "0014-agent-bus.md", "../arc42/08-crosscutting-concepts.md"]
date: 2026-11-08
---

# ADR-0016: Where the authentication prompt is shown

## Status

Accepted, 2026-11-08, on the maintainer's decision the same day (proposed 2026-11-08). Amendment accepted 2026-11-21, on the maintainer's decision the same day (proposed 2026-11-21), with point 7 added on the maintainer's decision of 2026-11-22: Linux Hello's own login screen as a greeter for greetd, subject to [spike 0311](../spikes/0311-greetd-greeter.md), and Linux Hello's prompt in a slot of KDE's lock screen as the goal (see *Amendment 2026-11-21*). Amendment accepted 2026-12-26, on the maintainer's decision the same day (option A on [eggkeep#766](https://github.com/Eggkeep/eggkeep/issues/766)): SDDM gets PAM lines of its own, which correct point 2 (see *Amendment 2026-12-26*). Amendment accepted 2026-12-27, on the maintainer's decision the same day (option A on [eggkeep#768](https://github.com/Eggkeep/eggkeep/issues/768)): the lock screen keeps the PAM module's text, and the slot is no longer a goal (see *Amendment 2026-12-27*). Amendment accepted 2026-12-28, on the maintainer's decision the same day (option A on [eggkeep#854](https://github.com/Eggkeep/eggkeep/issues/854)): one line of text on SDDM's login screen after a restart (see *Amendment 2026-12-28*). Amendment accepted 2026-12-31, on the maintainer's decision the same day (option A on [eggkeep#790](https://github.com/Eggkeep/eggkeep/issues/790)): the installation offers Eggkeep's own login screen (see *Amendment 2026-12-31*).

## Context

UX1 to UX5 want the login manager, the lock screen and in-session prompts to look the same and to show the active method. [Spike 0009](../spikes/0009-plasma-prompt-component.md), read at Plasma 6.8.2 and SDDM `develop`, found that neither login manager nor lock screen has a slot for a third-party prompt:

- **SDDM** loads a whole theme directory and has no theme inheritance; a theme can import any QML module on the greeter's path.
- **The Plasma Login Manager** (new in 6.8, a fork of SDDM) compiles its greeter QML in and has no theme hook.
- **The lock screen** in 6.8.2 is `lockscreen/LockScreen.qml` in the shell package named by `ShellPackage`, which also selects plasmashell's shell. From 6.8 it lists Password, Smartcard, Fingerprint, Face and Universal 2 Factor as PAM services `kde`, `kde-smartcard`, `kde-fingerprint`, `kde-face`, `kde-u2f` and shows their PAM info and error text. Plasma 6.6.x, which Ubuntu 26.04 ships, has only `kde`, `kde-fingerprint` and `kde-smartcard`.
- **One QML module** in the system QML directory can be imported by all hosts, as `org.kde.breeze.components` already is. The page around it differs per host.
- A prompt can only see method state over the **system bus** ([ADR-0014](0014-agent-bus.md)).

| Option for the lock screen | Pros | Cons |
| :-- | :-- | :-- |
| **A. Stock services**: configure the `kde-face` and `kde-fingerprint` services (Plasma 6.8 and later) and show their PAM text | No QML of ours, no fork; works with what KDE ships | Text only, no live camera state; one method per service, not the parallel face, fingerprint and PIN of UX3; not on 6.6 |
| B. Fork of `org.kde.plasma.desktop` limited to `lockscreen/` | Our component on the lock screen | Replaces what plasmashell loads when the same key is used; tracks Plasma releases |
| C. Propose a method-state slot in `LockScreenUi.qml` upstream | The clean end state | Needs KDE's agreement and a release; nothing to ship until then |

| Option for the login manager | Pros | Cons |
| :-- | :-- | :-- |
| **D. Own SDDM theme package** (a Breeze fork) importing the shared module | Works today in SDDM | We own a theme and follow Breeze |
| E. An upstream patch to SDDM or the Plasma Login Manager | No fork | The Plasma Login Manager has no theme hook, so only this works there; needs upstream |

## Decision

1. **One shared QML module**, `Auth Prompt QML Component`, installed in the system QML directory with its URI under the ADR-0012 prefix. Every host imports it; it reads state from the Agent on the system bus ([ADR-0014](0014-agent-bus.md)).
2. **Lock screen: option A on Plasma 6.8 and later**, with C proposed upstream once the first release shows what is missing. On Plasma 6.6.x the lock screen runs the face, fingerprint and PIN methods inside the `kde` service through `pam_linuxhello`, text only. Option B is not adopted.
3. **SDDM: option D.** The Plasma Login Manager is supported only after an upstream change (option E) and is not part of 1.0.
4. **In-session Prompt UI:** the shared module in a Linux Hello window outside the calling app.

The parallel-methods rule of UX3 therefore holds at SDDM, `sudo` and the console, where one PAM conversation runs all methods, and not on the 6.8 lock screen, where KDE already runs separate PAM services. [Spike 0007](../spikes/0007-pam-dbus-method-state.md) noted the clash; this ADR resolves it in favour of KDE's services at the lock screen.

### Amendment 2026-11-21 (accepted): Linux Hello's own login screen under greetd, and Linux Hello's prompt inside KDE's lock screen

The decision above gave the login screen an SDDM theme of Linux Hello's own (option D) and the Plasma 6.8 lock screen KDE's own face and fingerprint services (option A). The [UI proposals of November 2026](../notes/ui-proposals-2026-11.md) drew both, state by state, and reading SDDM's and KDE's source for them showed what each can and cannot show. On that basis the maintainer chose differently for both places.

In plain words: Linux Hello writes its own login screen, a small program that sits on top of greetd, a minimal login service, and can start any desktop installed on the machine. On the lock screen it stays inside KDE's own lock screen and asks KDE for a place where Linux Hello's prompt can sit. It does not write a lock screen of its own.

**Why the login screen changes.** A PAM module talks to the screen only through the *PAM conversation*: questions, and lines of text marked as information or error. SDDM, the login screen Plasma uses, handles that conversation in a way no theme can repair:

- SDDM's daemon answers every PAM question itself, with the text typed into the greeter, so the module's own question ("PIN (or use the fingerprint sensor or the camera, then press Enter):") never appears (`Display::slotRequestChanged` in SDDM's `develop` branch).
- Every PAM error line makes the greeter treat the login as failed at once, while the fingerprint and the face may still be running (`Display::slotAuthError`). The [ADR-0024](0024-agent-status-interface.md) amendment sends severe conditions, such as "The TPM no longer holds the key that your PIN opens…", as error lines.
- PAM starts only when the person presses Enter, so nothing about the attempt can be shown before that.

greetd is a small login service that runs PAM and starts the chosen desktop as the person; the screen is a separate program, the *greeter*, that talks to greetd over a socket. greetd passes each PAM question to the greeter with its text and its kind (a visible or secret question, an information line or an error line) and waits for the answer (manual page `greetd-ipc(7)`, read on the Arch Linux mirror of version 0.10.3). The greeter can then show what the module says, with the right severity, as soon as an account is chosen. It reads the installed desktops from `/usr/share/wayland-sessions` and `/usr/share/xsessions`, as GDM and SDDM do, so the same login screen starts Plasma, GNOME or any other desktop.

**Why the lock screen changes.** On Plasma 6.8, KDE runs one PAM service per method (`kde` for the password, `kde-fingerprint`, `kde-face`) and draws a row for each. Filling those services with Linux Hello (option A) splits one sign-in into a separate prompt at the Agent for each method, needs a new module argument that limits a service to one method, and shows no information line from the fingerprint and face rows (no handler was found in `LockScreenUi.qml` or `MainBlock.qml`). A slot in KDE's lock screen for Linux Hello's prompt (option C) shows the same method tiles as the login screen and the live state of every method.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **F. Login: a greeter of Linux Hello's own for greetd** | Shows every PAM question and line with its kind; starts any desktop; needs nobody else's change | Linux Hello owns the login screen: its look, keyboard layouts, accessibility and translations; people move from SDDM, GDM or the Plasma Login Manager to greetd |
| D. Login: an own SDDM theme (the earlier decision) | Works inside SDDM, which Plasma installs | Cannot show the module's question; an error line ends the attempt in the greeter |
| E. Login: a change to SDDM upstream | No screen of Linux Hello's own | Nothing ships until SDDM releases it; the Plasma Login Manager needs the same |
| **C. Lock: a slot in KDE's lock screen** | One look with the login screen; live state of every method | Needs KDE's agreement and a release |
| A. Lock: KDE's stock services (the earlier decision for 6.8) | No QML of Linux Hello's own | Separate prompts per method; no information lines from the method rows |
| G. Lock: a lock screen of Linux Hello's own | Full control | On Wayland only the locker the compositor trusts can lock safely; KWin, KDE's compositor, starts KDE's own, and is listed as not supporting `ext-session-lock-v1`, the standard protocol that lets another program lock the screen |

**Decision: option F for the login screen and option C for the lock screen.**

1. **The login screen is a greeter of Linux Hello's own for greetd,** written in QML around the shared Auth Prompt (decision 1). It lists every installed desktop and starts the chosen one through greetd. This replaces decision 3. It holds only if [spike 0311](../spikes/0311-greetd-greeter.md) answers yes: a QML greeter under greetd signs a person in with `pam_linuxhello` to Plasma on Wayland and to one other desktop, and shows every question and line with its kind. If the spike answers no, decision 3 stands, with the live method row of the UI proposals (login proposal B).
2. **SDDM and the Plasma Login Manager are not given a Linux Hello theme.** `pam_linuxhello` still works in them through the shipped `login` PAM lines; the person types the PIN and sees what SDDM's own theme shows, which for the stock Breeze theme is "Login Failed" and no line of the module.
3. **The lock screen's goal is option C.** Linux Hello proposes to KDE a slot in the lock screen for a part that shows method state, can answer the PAM conversation and can set the field's placeholder. The proposal is made now, not after the first release as decision 2 said. In the slot sits the shared Auth Prompt, and `pam_linuxhello` runs every method in the `kde` service.
4. **Linux Hello writes no lock screen of its own** (option G), for the reason in the table: an unlocker that the compositor does not trust can be drawn over or bypassed, which is the worst kind of bug a lock screen can have. The wayland.app table is a secondary source; KWin's own code was not checked.
5. **No screen part runs a program.** The greeter talks only to greetd's socket and to the Agent over its D-Bus interface `io.github.LinuxHello.Agent1`; the part in the lock screen talks only to the Agent. Neither starts `linuxhello-ctl`, `busctl` or any other command (the maintainer's rule in the UI proposals: starting a program is slower, adds code an attacker can use, and a program found by name through `PATH` can be swapped for a fake one).
6. **Decisions 1 and 4 are unchanged.** The shared QML module is now imported by the greeter and by the part in the lock screen's slot.
7. **Until KDE ships the slot, the lock screen uses option A of the first table, on Plasma 6.6 and 6.8 alike** (decided by the maintainer on 2026-11-22). `pam_linuxhello` sits first in the `kde` PAM service, KDE's password service, through the shipped `unlock` lines, and runs the PIN, the fingerprint and the face in one conversation; the lock screen shows the module's question and lines as text. This replaces decision 2's use of KDE's stock face and fingerprint services on 6.8. On 6.8, KDE's own `kde-fingerprint` and `kde-face` services must not also claim the sensor and the camera, or two programs compete for the same device; how to keep them off without rebuilding KDE is not yet known ([eggkeep#327](https://github.com/Eggkeep/eggkeep/issues/327)).

Not decided here: how KDE's `kde-fingerprint` and `kde-face` services are kept off the sensor and the camera on Plasma 6.8 (point 7); which small compositor shows the greeter; how the greeter and the lock screen's part learn the id of the prompt that the PAM module opened, and may subscribe to it; and the full list of what a login screen must do besides signing in (keyboard layout, screen reader, shutdown, more than one monitor), which spike 0311 collects.

**Consequences of the amendment.** Linux Hello owns a login screen and its accessibility and translations, and is supported only for people who switch to greetd. `workspace.dsl` and [section 5](../arc42/05-building-block-view.md) replace the `SDDM Theme` component with the `Linux Hello Greeter` and the SDDM login manager with greetd; if spike 0311 answers no, they go back. The runtime view of a login in [section 6](../arc42/06-runtime-view.md) changes from SDDM to greetd once spike 0311 has answered. Until KDE ships the slot, the lock screen shows only PAM text, through the `kde` service (point 7).

### Amendment 2026-11-29 (accepted): where the Agent reads its prompt hosts

Linux Hello's login screen, the Linux Hello Greeter, runs under greetd as an account of its own (`_greetd` on Ubuntu), not as the person signing in. To show live method tiles it must follow the sign-in attempt that the PAM module opened for that person (a *prompt*, the Agent's record of one attempt). The Agent lets an account do that only if the account is a *prompt host*, and then only for login attempts that root started ([ADR-0014](0014-agent-bus.md), amendment of 2026-11-22). The Agent has a list of prompt hosts, but nothing fills it, so the greeter's tiles cannot follow a real login ([eggkeep#317](https://github.com/Eggkeep/eggkeep/issues/317)). [Spike 0317](../spikes/0317-prompt-discovery.md) left open where the list comes from: the admin policy directory or the Agent's service unit.

| Option | For | Against |
| :-- | :-- | :-- |
| **U. The Agent's systemd unit:** the variable `LINUXHELLO_PROMPT_HOSTS`, a list of account names, set in a drop-in file under `/etc/systemd/system/linuxhello-agent.service.d/` | Only root can write it; the installer that installs the greeter adds it and the uninstaller removes it; it is read once at start, like the rest of the unit; no change to the policy format | A change needs a restart of the Agent |
| P. A new key in the admin policy directory (`/etc/linuxhello/policy.d`) | Next to the other settings an administrator makes | The policy files hold the routing policy of [the policy semantics](https://github.com/Eggkeep/eggkeep/blob/main/docs/policy-semantics.md), and a file that cannot be parsed turns the whole policy into "PIN only"; a typo in a login-screen setting would then change every sign-in |

**Decision: option U.**

1. The Agent reads `LINUXHELLO_PROMPT_HOSTS` once at start: account names separated by commas or spaces. Each name is looked up in `/etc/passwd`, and its uid becomes a prompt host.
2. A name that is not found is left out and named on the Agent's standard error, which goes to the journal. A name that resolves to root (uid 0) is left out too, because root opens the login prompts and needs no permission to follow them. Without the variable, or with nothing usable in it, there are no prompt hosts, as before; a mistake never grants more.
3. `scripts/prototype/install.sh --greeter` writes the drop-in with the account greetd runs its greeter as (the `user` of `[default_session]` in `/etc/greetd/config.toml`, `_greetd` on Ubuntu) and restarts the Agent; `uninstall.sh` removes it. A package would ship the same drop-in with the greeter package.

**Consequences of the amendment.** The greeter's account can follow login attempts once the greeter is installed, and no other account can unless root names it. An administrator sees and changes the setting with `systemctl cat linuxhello-agent` and `systemctl edit linuxhello-agent`. Renaming the greeter's account needs the drop-in changed and the Agent restarted.

### Amendment 2026-12-26 (accepted): how SDDM takes the PIN and the finger

Point 2 of the amendment of 2026-11-21 says that `pam_linuxhello` still works in SDDM "through the shipped `login` PAM lines". That was wrong in two ways. The `login` lines go into the file of the text console, which SDDM does not read. And in SDDM's own file those lines would make it refuse the account password, because SDDM gives every question the text that was typed before.

SDDM gets lines of its own instead, which try the account password first. [ADR-0023](0023-pam-module-and-login-failure.md), third part of the amendment of 2026-12-26, has the lines and the reasons. The rest of point 2 stays: SDDM gets no Linux Hello theme and shows none of its messages. For the Plasma Login Manager nothing is shipped and nothing has been tested, so it takes the account password only.

### Amendment 2026-12-27 (accepted): the lock screen keeps the module's text

The amendment of 2026-11-21 made it a goal that KDE's lock screen shows Linux Hello's live tiles, one per sign-in method, in a *slot*: a place KDE would add for another program's part. KDE declined on 2026-12-26 ([KDE bug 530758](https://bugs.kde.org/show_bug.cgi?id=530758)): for security it does not let other programs add code to its lock screen. It invited Linux Hello to submit code to KDE for review instead ([KDE's answer](../notes/kde-lock-screen-slot-proposal.md#outcome)).

Today the lock screen unlocks with the PIN and the finger. It shows Linux Hello as text: `pam_linuxhello` sits in KDE's password service `kde`, and KDE prints the module's lines.

| Option | For | Against |
| :-- | :-- | :-- |
| **A. Keep the text, and offer KDE general fixes** | Works today; each fix is small enough to review and helps every unlock method | No live tiles on the lock screen |
| B. Submit the tiles themselves to KDE | One look at login and unlock, if KDE accepts | KDE would carry code that only Linux Hello uses, so another no is likely (an estimate) |
| C. Ship a layer of our own over KDE's lock screen | Tiles soon | It covers KDE's clock, any Plasma release can break it ([spike 0343](../spikes/0343-lock-screen-shell-package.md)), and it is what KDE just declined |

**Decision: option A.**

1. **The slot is no longer a goal.** This replaces point 3 of the amendment of 2026-11-21, and the parts of points 5 and 6 about the lock screen's slot.
2. **The arrangement of point 7 is now the design, not a stop-gap:** `pam_linuxhello` runs every method in the `kde` service, and the lock screen shows the module's text. What point 7 says about KDE's own fingerprint and face services on Plasma 6.8 still holds.
3. **Linux Hello ships nothing that draws on the lock screen:** no lock screen of its own (point 4 stays) and no layer over KDE's.
4. **Linux Hello offers KDE fixes that help every unlock method.** The first two are in [the note about KDE](../notes/kde-lock-screen-slot-proposal.md#what-eggkeep-offers-kde-instead). Nothing in Linux Hello waits for them. Each is sent only after the maintainer has approved its text.

**Consequences of the amendment.** *Easier:* nothing on the lock screen depends on KDE's internal files, and there is one component less to build. *Harder:* two of the [user-experience requirements](../arc42/08-user-experience.md) are given up on the lock screen: always showing which method is active (UX1), and looking the same as the login screen (UX5). What a person learns there is only what the module can say in a line of text. `workspace.dsl` and [section 5](../arc42/05-building-block-view.md) lose the component `Lock Screen Prompt`.

### Amendment 2026-12-28: one line on SDDM's login screen after a restart

**In one sentence:** after a restart the login screen says "This computer was restarted. Use your PIN to log in." before anybody types, in a box on top of the login screen the person already has.

**Why.** After a restart a finger and the face do not count until the PIN was typed once ([ADR-0029](0029-biometric-unlock-tpm-policy.md)). People meet that rule first at the login screen. On a Kubuntu computer that screen is SDDM, a login program whose look is a *theme*: a directory of files that SDDM loads. SDDM's usual theme, Breeze, shows nothing that Linux Hello says, and `pam_linuxhello`, the part of Linux Hello that a login program loads, starts only after the person has pressed Enter. So a finger is refused without a word and looks like a broken reader. The maintainer asked for the line on 2026-12-28 ([eggkeep#836](https://github.com/Eggkeep/eggkeep/issues/836)).

**What stands in the way.** Point 2 of the amendment of 2026-11-21 says that SDDM is not given a Linux Hello theme. It was decided because no theme can show the module's questions. This line needs no question from the module.

| Option | For | Against |
| :-- | :-- | :-- |
| **A. A thin layer over the theme in use:** a theme of ours that loads the person's own theme and draws one box on top | The person's login screen stays as it is; tried at a real login | Linux Hello becomes the theme that SDDM starts, so a fault in it reaches the login screen |
| B. Nothing on SDDM; the website and the setup explain the rule | Nothing can break | The person learns it from a finger that does not work |
| C. Only in Linux Hello's own login screen, the greeter for greetd | It can ask the Agent and show more than one line | Few people replace their login screen |

**Decision: option A.** Not built yet.

1. **The layer is a theme named `linuxhello`.** It reads the name of the theme in use from `/etc/sddm.conf.d/kde_settings.conf`, where KDE's system settings write it, loads that theme with its own settings, and draws the box on top. A person who changes the theme in the system settings gets the new one below the box.
2. **A file of its own switches it on:** `/etc/sddm.conf.d/zz-linuxhello.conf` names the theme. No file of SDDM or KDE is changed. Without that file SDDM looks as before, so removing the package or deleting the file is the way back.
3. **The line comes from a small file that the Agent writes** and the layer reads when the login screen opens. The layer asks the Agent nothing and starts no program. The file says only that the PIN is needed first, and names no person. The file is `/run/linuxhello/login.conf`, with the one setting `pin-first=true`; the words are in the layer. It is there from the start of the computer until somebody has typed the right PIN, and only when a finger or a face is set up. With several people the first right PIN of anyone removes it, because an account that is never used would keep it for ever.
   **While the PIN is paused, the line says something else** (added 2026-12-29). When too many wrong PINs were typed on the computer, Linux Hello sends no PIN to the TPM, the chip that checks it, for a while, so that the chip does not lock itself for everybody ([ADR-0024](0024-agent-status-interface.md), amendment of 2026-12-28). That pause outlasts a restart. "Use your PIN to log in." would then send people to a PIN that is refused, which happened on a real computer on 2026-12-29. In that case the file holds `pin-paused=true` instead of `pin-first=true`, and the line says "The PIN is paused. Use your account password to log in." It says so only when nobody's PIN is taken. A person who ended the pause early with the account password has a PIN that works, also after the next restart, and a line that names nobody must not hide it. A pause can begin or end while the login screen is open, so the Agent looks again every ten seconds until the first right PIN, and the layer reads the file again every two seconds.
   **A person's own lock counts like the pause** (added 2026-12-29, [eggkeep#883](https://github.com/Eggkeep/eggkeep/issues/883)). Besides the pause for the whole computer there is a lock for one account: after too many wrong PINs for that account Linux Hello refuses its PIN for a while, even when it is right, and this lock also outlasts a restart. On a computer with one person the line would again ask for a PIN that is refused. So when every PIN is either paused or locked in this way, the file holds `pin-paused=true` and the line names the account password. The words are the same in both cases on purpose: a sentence of its own would tell everybody in front of the screen that somebody typed wrong PINs for an account. Looking at the lock counts no try.
4. **A fault never stops the login screen.** If the theme below cannot be loaded, the layer loads SDDM's built-in theme. If the layer itself cannot be loaded, SDDM does the same.
5. **Only for SDDM with Qt 6**, the version in Ubuntu 26.04. Nothing was tried on Ubuntu 24.04, and nothing is shipped for the Plasma Login Manager.

**What was tried,** on 2026-12-28 in a virtual machine with Ubuntu 26.04 and SDDM 0.21, each time with a real start of the login screen and a real login with the account password:

| Case | The login screen | The login |
| :-- | :-- | :-- |
| Breeze below, with the line | Breeze and the box below the password field | Works, also after a wrong password; "Login Failed" is shown as before |
| Breeze below, no line to show | Breeze without a box | Works |
| Another theme below (Maya) | Maya; SDDM's keyboard on the screen covered the box | Works |
| The theme below is broken or missing | SDDM's built-in theme | Works |
| The layer itself is broken or deleted | SDDM's built-in theme | Works |

**Not tried:** the PIN and the finger with the layer, several screens, a theme that loads and then hangs, and a change of the theme in KDE's system settings.

**Consequences.** *Easier:* people read the rule before they meet it, on the login screen they know. *Harder:* Linux Hello ships a theme again and has to test it with each SDDM release. A fault that neither SDDM nor the layer notices, such as a box in the wrong place, is seen by everybody at the login screen. On the lock screen point 3 of the amendment of 2026-12-27 stays: Linux Hello draws nothing there, because KDE does not want other programs' code in it. SDDM is different in that themes are its documented way to change the screen.

### Amendment 2026-12-31 (accepted): the installation offers Eggkeep's own login screen

Status of this amendment: accepted on 2026-12-31, on the maintainer's decision the same day (option A on [eggkeep#790](https://github.com/Eggkeep/eggkeep/issues/790); proposed 2026-12-27). Decided; the question in the installation is being built.

**In one sentence:** whoever installs Eggkeep is asked whether Eggkeep's own login screen should take the place of the one they have, with yes as the recommended answer, and can go back with one command.

**Why.** Kubuntu's login screen is SDDM. It waits for Enter before it asks Eggkeep anything, and it shows none of Eggkeep's messages. A person who touches the fingerprint reader first, as at the lock screen, is not let in and is not told why. That happened to the maintainer on 2026-12-27. Eggkeep's own login screen, built under [greetd](../arc42/12-glossary.md#greetd) since the amendment of 2026-11-21, listens from the start and says what it waits for. Until now a person had to know of it, install one more package and run two commands. It ran in place of SDDM on the maintainer's own computer for the first time on 2026-12-31.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. Offer it, and keep SDDM possible** (chosen) | The finger and the face work as people expect, with words on the screen | Another look than KDE's; Eggkeep has to maintain a login screen for more people |
| B. SDDM only, with a longer wait for the finger | Little to do; a second touch then helps | Enter still comes first, and nothing says so |
| C. SDDM takes only the password and the PIN | Nothing fails without a reason | No finger and no face when signing in |

1. **One question.** The package `eggkeep-desktop` asks it during its first installation, after the question where to use Eggkeep. Yes is marked at the start. The text says how to go back and how to sign in on the text console.
2. **Only a person can say yes.** An installation that nobody watches, such as one by a script, leaves the login screen as it is. A login screen that changes without a word could keep people out of a computer that nobody sits at. An administrator can give the answer in advance, with Ubuntu's own means for such questions (*preseeding*).
3. **An upgrade asks nothing and changes nothing.** `sudo dpkg-reconfigure eggkeep-desktop` asks again.
4. **The package `eggkeep-greeter` is recommended by `eggkeep-desktop` and not required.** Whoever leaves it out is not asked, and removing it brings the earlier login screen back.
5. **The switch happens at the next restart,** never while somebody is signed in. `sudo eggkeep-greetd disable` goes back.
6. **SDDM keeps its lines and its message after a restart** (amendments of 2026-12-26 and 2026-12-28), for those who say no or go back.

**Consequences of the amendment.** *Easier:* a finger or a face works at the login screen without knowing an order of keys, and the screen can say why something is refused. *Harder:* a fault in Eggkeep's login screen now reaches everybody who said yes, and the text console is then the way in. Accessibility, translations and keyboard layouts of a login screen matter more than before. The first gap of that kind was found the same day: it always had an American keyboard ([eggkeep#957](https://github.com/Eggkeep/eggkeep/issues/957), repaired).

## Consequences

**Easier:** no shell-package fork; a small shared component; the lock screen follows KDE's own method list.

**Harder:**

- UX2 and UX4 text at the lock screen is whatever the PAM services print; there is no live camera state there.
- Face on the lock screen needs Plasma 6.8; on 6.6.x it is text inside the password service.
- We own an SDDM theme and follow Breeze changes.
- Not verified (spike 0009): whether the `sddm` greeter has a session bus, how the Plasma Login Manager sets up its bus and PAM, and addressed signal delivery to one peer.
- [Section 5](../arc42/05-building-block-view.md) and [workspace.dsl](../workspace.dsl) name `SDDM Theme` and `Lock Screen Shell Package`; once this is accepted the second becomes "stock services, no package" and the component is removed.
