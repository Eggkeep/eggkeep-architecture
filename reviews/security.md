---
type: review
subject: "Security review of Eggkeep's architecture of 2 January 2027: where the design leaves an attacker a way in, what holds up, and what to do first"
artifact: review-security-architecture-2027-01
status: draft
owner: "@atterdag"
concepts: [security-review, threat-model, trust-boundaries, tpm, pam, supply-chain]
tags: [review, security, architecture]
sources: ["../arc42/08-security.md", "../arc42/08-trust-chain.md", "../arc42/11-risks-and-technical-debt.md", "../arc42/12-glossary.md", "../workspace.dsl", "../adr/0007-unattended-agent-loops.md", "../adr/0014-agent-bus.md", "../adr/0020-presence-and-verification.md", "../adr/0023-pam-module-and-login-failure.md", "../adr/0027-settings-page-calls.md", "../adr/0029-biometric-unlock-tpm-policy.md", "../adr/0031-lead-works-under-standing-rules.md", "../adr/0032-lead-merges-maintainer-certifies-after-review.md", "../adr/0034-prompt-ui-program.md", "../adr/0035-portable-passkeys-in-a-separate-database.md", "../adr/0036-tpm-forgets-a-wrong-pin-after-ten-minutes.md", "../adr/0037-own-package-repository.md", "../spikes/0136-biometric-match-ties-to-tpm.md", "../spikes/0142-revoke-old-root-key-blob.md", "../spikes/0343-lock-screen-shell-package.md", "../spikes/0616-prompt-window-from-its-system-unit.md", "https://github.com/Eggkeep/eggkeep/blob/main/docs/security/threat-model.md", "https://eggkeep.lemche.net/security-review.html"]
date: 2027-01-02
---

# Security review of the architecture, 2 January 2027

Eggkeep signs a person in to a Linux desktop and to websites with a PIN, a fingerprint or the face. A flaw in such a program is worth a lot to an attacker, so this note asks of the design: where could an attacker get in, and does the design stop them? It lists 39 findings in eight groups, says what already holds up, and proposes an order of work. After reading it you know the five weaknesses that matter most, which of them need a decision by the maintainer, and how far each finding can be trusted. Terms that may be new to you are explained where they first appear and in the [glossary](../arc42/12-glossary.md).

## What was reviewed, and how far to trust it

**An AI model made this review by reading. It is not an audit.** Nothing was run, no real hardware was used, and nobody outside the project has checked it. The findings are unfixed unless the text says otherwise.

The review read this repository at commit `d6e5fb5` (the Arc42 sections, the 39 decision records, the spikes and the C4 model) and the code repository [`eggkeep`](https://github.com/Eggkeep/eggkeep) at commit `ffc9284` (its threat model, its list of security properties, everything under `security/` and `packaging/`, and the source code wherever a statement of the design could be checked against it).

An earlier review, [published on the project's website](https://eggkeep.lemche.net/security-review.html) with findings numbered R-01 to R-39, looked for faults in the code. This one looks at the shape of the system: which part trusts which, and what follows when one of them lies or is taken over. A finding here that builds on an earlier one says which.

Every line cited below was opened and read for this review. Three words mark how much weight a finding carries:

- **Read** means the cited text or code says what the finding says.
- **Reasoned** means the finding follows from what was read, but nobody tried the attack.
- **Assumed** marks behaviour of a chip, the Linux kernel or another project that neither the project nor this review has tested. Each assumption is named.

## The attackers this review has in mind

The project's [threat model](https://github.com/Eggkeep/eggkeep/blob/main/docs/security/threat-model.md) names the attackers it designs against. Four of them appear throughout this note, so here they are in words:

- **A rogue program of the same user:** a program that runs under the person's own account, for example a browser extension that broke out, or an app the person installed. It can read the person's files and talk to every service the person can talk to. The threat model calls it actor M2.
- **Another local user:** someone with an account of their own on the same computer (actor M1).
- **A person with the machine in hand:** a thief, or a colleague who finds the screen unlocked for a minute (actor M4).
- **A supply-chain attacker:** someone who gets bad code into the program before it reaches the user, through a dependency, the build or the download (actor M5).

An attacker who is already root, the administrator account of the machine, is outside what Eggkeep claims to resist.

## The parts, and the boundaries between them

The following parts are named in the findings. The **Agent** is Eggkeep's central service: it runs under an account of its own, serves every user of the machine, and decides whether a sign-in or a passkey request succeeds. The **TPM provider** is the only part that talks to the TPM (Trusted Platform Module), the chip that keeps keys so that no software can copy them. The **PAM module** is the piece that Linux's sign-in system (PAM, Pluggable Authentication Modules) loads into the login screen, the lock screen and `sudo`; it asks the Agent. The **uhid helper** makes the virtual security key that browsers see. The **prompt** is the window that asks the person to confirm. The **greeter** is Eggkeep's own login screen. fprintd is the Linux service that reads fingerprint sensors, Howdy the program that recognises a face, and KeePassXC the password manager whose file format holds the passkeys a person may copy to another computer.

The diagram below shows these parts as they are deployed today, grouped by the account each runs under. Each arrow is a crossing from one level of trust to another, labelled with what guards it. Read it from left to right: what the person's own programs can reach, then Eggkeep's services, then the hardware.

```mermaid
flowchart LR
  subgraph user["The person's account: not trusted by the design"]
    apps["Browser, apps, a rogue program"]
    hosts["sudo in a terminal, KDE's lock screen, System Settings (load the PAM module or the settings page)"]
    prompt["Prompt (system unit, runs as the person, confined)"]
    bridge["KeePassXC bridge (system unit, runs as the person, confined)"]
  end

  subgraph greet["Login screen account"]
    greeter["Greeter (no AppArmor profile)"]
  end

  subgraph svc["Eggkeep's own accounts"]
    agent["Agent (one for all users)"]
    ctap["uhid helper"]
    tpmp["TPM provider"]
    face["Face check and face recording (run Howdy)"]
    logins["Login-screen settings, plus two root units"]
  end

  subgraph ext["Other projects"]
    fprintd["fprintd"]
    polkit["polkit"]
  end

  subgraph hw["Kernel and hardware"]
    tpm["TPM"]
    sensors["Camera, fingerprint reader"]
    uhid["Virtual security key"]
  end

  apps -- "key file, one user only (udev rule)" --> uhid
  uhid --> ctap
  ctap -- "system bus, helper's account only" --> agent
  apps -- "system bus, any user; caller's user number from the bus" --> agent
  hosts -- "system bus, and the PIN socket (open to all, one PIN per announced prompt)" --> agent
  greeter -- "system bus and PIN socket" --> agent
  agent -- "starts it through systemd, allowed by a polkit rule" --> prompt
  prompt -- "the person's Wayland socket" --> apps
  agent -- "socket, Agent's group" --> tpmp
  agent -- "sockets, Agent's group" --> face
  agent -- "socket handed over by systemd" --> bridge
  agent -- "polkit rule for the Agent's service" --> fprintd
  apps -. "fprintd's own rule: the active session may enrol" .-> fprintd
  tpmp -- "device file, group tss" --> tpm
  face --> sensors
  fprintd --> sensors
  logins -- "polkit asks an administrator" --> polkit
```

Notice three things. The Agent sits on every path, so what it says is believed everywhere. The PIN enters from the left-hand box, the one the design does not trust. And the dotted arrow reaches fprintd without passing the Agent. The first three groups of findings are about exactly these.

This picture differs from the one in the threat model, which still draws the Agent, the TPM provider and the prompt inside the user's session (finding H-1).

## The five findings that matter most

**1. The PIN is typed where the person's own programs can read it (findings A-1 to A-4).** The PIN is the root of Eggkeep's [trust chain](../arc42/08-trust-chain.md): whoever knows it can unlock every key. Yet at `sudo` in a terminal and at KDE's lock screen the PIN passes through a program that runs under the person's account, and the passkey prompt finds the screen through a socket file that the person's programs can replace. A rogue program that captures the PIN once can replay it, and every other defence against such a program assumes it does not know the PIN.

**2. The Agent's word alone is the sign-in verdict (finding B-1).** The PAM module lets a person in when the Agent answers "success". No proof from the TPM reaches the module. So one flaw in the Agent is sign-in as any enrolled user at any time, and administrator rights wherever that user may use `sudo`. The threat model covers an Agent that is missing, not one that lies.

**3. The TPM's limit on PIN guesses can be reset without a secret (finding C-1).** A TPM refuses further tries after a few wrong ones. Whoever holds the chip's administration password can lift that refusal, and Eggkeep relies on that password being empty. Someone who starts a stolen computer from a USB stick, with a disk they can read, can therefore guess, reset and guess again. Two decision records promise more than that.

**4. A fingerprint can be enrolled without Eggkeep noticing, and then opens the passkeys without a time limit (findings D-1, D-2).** The design promises that adding a finger needs the PIN. fprintd's own rule lets anyone in the active session enrol a finger directly, and Eggkeep ships nothing that forbids it. After the first PIN since the computer started, a finger at the lock screen reopens the passkeys for as long as the computer stays on.

**5. The agent that writes the code holds every credential between unreviewed code and a user's machine (findings G-1 to G-4).** Most of Eggkeep is written by an AI agent, called the Lead, that works under the maintainer's account and signs with the maintainer's key. The check that a release was reviewed accepts a tag by its name without checking who signed it, and the install script is published from the main branch before any review.

## All findings

Each finding has an identifier of this review (a letter for the group and a number), one or two sentences that state it, a severity, the evidence, and whether the project's documents already name it. **High** means that an attacker the project designs against reaches one of its main assets: the PIN, a sign-in, the passkeys or a release. **Medium** needs a further condition or reaches less. **Low** is hardening or a document that says something untrue. Paths that begin with `adr/`, `arc42/` or `spikes/` are in this repository; the others are in [`eggkeep`](https://github.com/Eggkeep/eggkeep/tree/ffc9284).

### A. Where the PIN is typed

| Id | Finding | Severity | Evidence | Already named? |
| :-- | :-- | :-- | :-- | :-- |
| A-1 | At `sudo` and at KDE's lock screen the PAM module asks for the PIN through the program that loaded it, which runs under the person's account. The lock screen takes its look from a package named in a file in the person's home directory. A rogue program of the same user can therefore read the PIN. | High | Read: [ADR-0023](../adr/0023-pam-module-and-login-failure.md), decision points 2 and 3; [ADR-0014](../adr/0014-agent-bus.md) ("the module runs inside `sudo`, the greeter helper and the lock screen"); [spike 0343](../spikes/0343-lock-screen-shell-package.md). Assumed: the lock screen loads a package the person installed | Only for X11, the older display system, and for the PIN socket (earlier finding R-01) |
| A-2 | The prompt is started by the system, but it reaches the screen through `wayland-0`, a socket file that belongs to the person. A rogue program can put its own display server there and read a PIN typed into the genuine window. The risk register says a copied window "changes only what is shown". | Medium | Read: [spike 0616](../spikes/0616-prompt-window-from-its-system-unit.md) ("could replace it … or read a PIN typed into it"); `security/systemd/eggkeep-prompt@.service`. Assumed: this works while KDE's own display server runs | In the spike only |
| A-3 | The present PIN, a new PIN and the password of the passkey file are typed into System Settings, which has no confinement. | Medium | Read: [ADR-0034](../adr/0034-prompt-ui-program.md), amendment point 6; `plasma/kcm/ui/PinSection.qml` | Stated, without a rating |
| A-4 | The genuine PIN window shows a fixed sentence such as "Change a rule of Eggkeep". It says neither which program asked nor what will change, and the Agent does not check that the asker sits at the machine. A rogue program, or the same user over a remote shell, can raise the real window; a PIN typed into it stores the attacker's rules or starts an enrolment. | Medium | Read: `crates/eggkeep-agent/src/api.rs` (`pin_question`); `plasma/eggkeep-prompt/qml/Prompt.qml`. Builds on R-37 and R-04 | No |

**Direction.** Take the PIN in one kind of place only: a surface that the Agent starts and that the person's programs cannot stand in for. At the login screen that is the greeter. Inside the session the design has to choose between a prompt under an account of its own with its own connection to the screen, which Windows calls the secure desktop, and approving by sensor only inside the session while the PIN is asked at the greeter and the lock screen. For `sudo`, the module can raise that window, or offer the sensor and the account password only. This choice is hard to undo and needs a decision record.

### B. The Agent as the one point of trust

| Id | Finding | Severity | Evidence | Already named? |
| :-- | :-- | :-- | :-- | :-- |
| B-1 | The PAM module returns success when the Agent's answer is the word "success". Whoever runs code as the Agent's account signs in as any enrolled user, and becomes root where that user may use `sudo`. | High | Read: `crates/pam-eggkeep/src/client.rs`, function `sensor_answer`; [ADR-0014](../adr/0014-agent-bus.md) ("one system service … serving all users") | No. The threat model's "unlock bypass" (T3) is about keys and its "PAM fails open" (T11) is about a missing Agent |
| B-2 | One Agent reads input from every local user and holds the key that signs fingerprint and face approvals, whose password is a file in the Agent's directory. After any user's first PIN since the computer started, a taken-over Agent can reopen that user's passkeys without the PIN until the next restart, also for users who have logged out. | Medium | Read: [ADR-0029](../adr/0029-biometric-unlock-tpm-policy.md), decision point 4 and "what the TPM does not enforce" | Partly, in ADR-0029 |
| B-3 | The TPM provider is a member of the Agent's group, and that group is what guards the sockets of the face check, the face recording and the KeePassXC bridge. | Low | Read: `security/systemd/eggkeep-tpm-provider.service` (`SupplementaryGroups=eggkeep`) | No |

**Direction.** For sign-in, the PAM module can send a random number and check a signature made by a key under the user's root key in the TPM, against a public key that root owns and that is fixed when the user enrols. The Agent could then forge a sign-in only while the TPM would let it. At logout, the user's unlock index, the TPM record that says "the PIN was entered", can be deleted and made again, so that only the PIN can write it; [spike 0136](../spikes/0136-biometric-match-ties-to-tpm.md) shows the mechanism. Splitting the Agent into a small core that gives verdicts and a front part that reads input would shrink what one flaw reaches.

### C. The TPM and a stolen computer

| Id | Finding | Severity | Evidence | Already named? |
| :-- | :-- | :-- | :-- | :-- |
| C-1 | Eggkeep sets no administration password (`lockoutAuth`) on the TPM and relies on its being empty. With it empty, the TPM's guess limit can be changed or lifted without any secret. [ADR-0036](../adr/0036-tpm-forgets-a-wrong-pin-after-ten-minutes.md) states that trying all six-digit PINs "takes about 19 years", and [ADR-0029](../adr/0029-biometric-unlock-tpm-policy.md) that a machine stolen while switched off "needs the PIN … also when its disk is not encrypted". Against someone who starts the machine from other media, neither holds. | High | Read: ADR-0036 ("the three numbers can be changed without any secret", "sets no administration password"). Assumed, from the TPM 2.0 specification: the command that lifts the refusal also works with an empty password on real chips | The threat model says attacks on the start-up chain are "not claimed"; the two sentences claim more |
| C-2 | Any program in the group `tss`, the group that may open the TPM, can do the same on a running machine, and can delete the unlock records or clear the chip. "Only the TPM provider may open the TPM" is true only among Eggkeep's own programs. | Medium | Read: `crates/eggkeep-tpm-provider/src/keys/unlock.rs` (the records are made under the owner hierarchy with no password) | Partly: the property is stated, its limit is not |
| C-3 | The policy accepts a PIN of four digits, while ADR-0036 reasons from six. | Low | Read: `crates/eggkeep-agent/src/policy/schema.rs` ("must be 4–64") | For disk PINs only |
| C-4 | A reset deletes files and nothing in the TPM. A saved copy of the old record still signs with the old PIN, and the unlock records are never removed, so a user can repeat reset and enrolment until the chip has no room, which stops enrolment for everyone. | Medium | Read: `crates/eggkeep-agent/src/methods/pin/tpm.rs` (`forget`); `unlock.rs` (removal only after a failed creation) | The first half yes (properties P-16, P-18), the second no |
| C-5 | Nothing checks what kind of TPM is present. In a virtual machine the keys are only as safe as the host's file that stands for the chip. | Low | Reasoned | No |

**Direction.** After setting the guess limit, set a random administration password and discard it or keep it for root; or bind the root key to the measured start-up state of the machine (register PCR 7). Both are hard to undo. Until one is decided, correct the two sentences and say that a stolen computer without disk encryption is not protected. A counter in the TPM that a reset advances would make old records useless; [spike 0142](../spikes/0142-revoke-old-root-key-blob.md) rejected it because it needs a new root key, but a reset makes a new one anyway.

### D. Fingerprint and face

| Id | Finding | Severity | Evidence | Already named? |
| :-- | :-- | :-- | :-- | :-- |
| D-1 | [ADR-0027](../adr/0027-settings-page-calls.md) promises that "a finger or a face can be added only by someone who knows the PIN". The same record notes that fprintd's own rule "lets anyone in the active session enrol for themselves without a check", and Eggkeep's rule for polkit, the Linux service that decides who may do a privileged action, allows the Agent and forbids nobody. A minute at an unlocked session gives a lasting way in. | High | Read: ADR-0027, context and consequences; `security/polkit/50-eggkeep-agent.rules`. Assumed: fprintd's default on Ubuntu is as the record says | As the reason for the decision only |
| D-2 | After one PIN since the computer started, a finger at the lock screen reopens the passkeys, also after the machine slept: "Only a restart brings the PIN back". The threat model, [section 8](../arc42/08-security.md) and the [trust chain](../arc42/08-trust-chain.md) still say "until the next lock". A copy of a fingerprint and a sleeping laptop give the screen and the passkeys. | Medium | Read: [ADR-0029](../adr/0029-biometric-unlock-tpm-policy.md), amendment on what opens the window | In the ADR; the other notes contradict it |
| D-3 | The caller tells the Agent where it is asking from, and the answer `login` is never checked. A program or a remote shell that says `login` starts the person's reader or camera and, on a match, opens the passkeys. This walks around the fix of R-37. | Medium | Read: `crates/eggkeep-agent/src/bus/logind.rs` (only `sudo` and `session` need a local seat), `bus.rs` | Builds on R-37 |
| D-4 | A finger given for `sudo` is not tied to what is being allowed, and the fingerprint is on for `sudo` by default. A rogue program runs `sudo` out of sight and waits for the next touch. | Medium | Read: `crates/eggkeep-agent/src/policy/defaults.rs` | Accepted in ADR-0023, not in the risk register |
| D-5 | If the command that installs face recognition stops early, Howdy's own sign-in line stays active and a face alone signs people in. If removing the line fails, the command only prints a warning. | Medium | Read: `packaging/deb/eggkeep-face` (`enable_face`) | No |
| D-6 | The unit that records a face runs Howdy's Python code as root with AppArmor as its only barrier, and the face is on at the login screen by default although the check for an infrared camera is a guess from the picture format. | Low | Read: `security/systemd/eggkeep-face-enrol@.service` | Partly |

**Direction.** Ship a polkit rule that reserves fprintd's enrolment for the Agent's service, and let the Agent ask for the PIN when fprintd's list of fingers differs from the list it recorded. Ask for the PIN again after a number of hours or failed matches. Accept `login` only from a greeter. Remove Howdy's line first, and refuse the face while it is there.

### E. The login screen and the way around Eggkeep

| Id | Finding | Severity | Evidence | Already named? |
| :-- | :-- | :-- | :-- | :-- |
| E-1 | The greeter sees every user's PIN and password, has no AppArmor profile, and before anyone signs in decodes account pictures that any local user can choose. | Medium | Read: `plasma/eggkeep-greeter/qml/Greeter.qml`; [section 8](../arc42/08-security.md) ("Eggkeep's login screen [has] no profile"). Reasoned: needs a flaw in the picture decoder | "No profile" only |
| E-2 | Typing the word `password` instead of the PIN hands over to the account password, at any time and not only when Eggkeep is out of order. Where an administrator asks for two factors, the password alone walks around the rule. | Medium | Read: [ADR-0023](../adr/0023-pam-module-and-login-failure.md), amendment "the word" | Partly; the risk register rates only the outage |
| E-3 | Two units that run as root and change the sign-in configuration have no sandbox, although section 8 promises one for every service. | Low | Read: `security/systemd/eggkeep-login-screen-on.service` | No |
| E-4 | After a sign-in with PIN or finger, KDE's password store (KWallet) stays closed, and no decision says how it opens. People will give it an empty password. | Low | Read: ADR-0023 ("the wallet stays closed") | As a cost only |

### F. Passkeys and the virtual security key

| Id | Finding | Severity | Evidence | Already named? |
| :-- | :-- | :-- | :-- | :-- |
| F-1 | A rogue program of the same user can put its own request for a website in place of the browser's request for the same website. The window shows the right name and the person approves the attacker's request. | Medium | Read: `crates/eggkeep-agent/src/passkey/window.rs` ("in place of an older one"). Assumed: the kernel shows the key's traffic to every program that has it open. Builds on R-36 | Partly (threat T1) |
| F-2 | Nothing limits how many genuine windows a program can raise, which teaches the person to touch without reading. | Medium | Read: `crates/eggkeep-agent/src/passkey/refusals.rs` (one refused request is remembered for five seconds) | No |
| F-3 | Passkeys that may be copied lie in a file the person's programs can read, behind a password the person chose. No PIN, TPM or guess limit protects that file. | Medium | Read: [ADR-0035](../adr/0035-portable-passkeys-in-a-separate-database.md), decision points 1 and 2 | The threat model (T25) describes a different attacker |
| F-4 | The accepted documents still allow weaker ways than the code: approval that lasts 60 seconds, approval by a click, and a level `none`. Someone who builds what the documents say would weaken the program. | Medium | Read: [ADR-0020](../adr/0020-presence-and-verification.md), decision points 1 and 2; [the policy note](../arc42/08-policy.md) | No |
| F-5 | The key tells any program, without a touch, whether the person has a passkey for a website. The audit record cannot name the website or show that a request was replaced. | Low | Read: `crates/eggkeep-agent/src/passkey.rs` | No |

This path is otherwise the strongest part of the design; see [What is sound](#what-is-sound).

### G. Building, releasing and installing

| Id | Finding | Severity | Evidence | Already named? |
| :-- | :-- | :-- | :-- | :-- |
| G-1 | The Lead signs its commits with the maintainer's key and uses the maintainer's GitHub login. The check that a release was certified accepts any tag whose name begins with `dco-certified-`, without checking its signature. Nothing technical keeps the Lead from certifying its own work. | High | Read: `scripts/ci/dco-check.sh`; [ADR-0031](../adr/0031-lead-works-under-standing-rules.md) (the signature is not a control "in a session on the maintainer's workstation") | Partly (ADR-0031; R-06, R-07, R-39) |
| G-2 | The Lead and the builds it starts run as the maintainer's user, next to the signing key. [ADR-0007](../adr/0007-unattended-agent-loops.md) rejected exactly that for another agent because it "would expose his signing keys, his GitHub login and his home directory". A poisoned dependency runs its build script there. | High | Read: ADR-0007, rejected options; ADR-0031, decision point 8 | No |
| G-3 | Text that the Lead reads, such as a public issue or the documentation of a dependency, can carry instructions meant for it. The threat model has no such attacker. | High together with G-1 and G-2 | Read: no mention in the threat model or the agents' rules | No |
| G-4 | The install script downloads the package that holds the signing key of the package source and installs it as root, without comparing a fingerprint. The script and that package are published from the main branch on every change, before the maintainer's review. Nothing is published yet. | High once published | Read: `packaging/install.sh`; `.github/workflows/docs-site.yml`; [ADR-0037](../adr/0037-own-package-repository.md) | No |
| G-5 | The tool with which the Lead merges refuses fewer files than [ADR-0031](../adr/0031-lead-works-under-standing-rules.md) reserves for the maintainer: not the script of the release gate, the package scripts, the install script or the dependency rules. | Medium | Read: the list in the merge tool against ADR-0031, decision point 4 | No |
| G-6 | New dependency code gets no review and no waiting time; the check on which the claimed build level rests is described but not built; the key of the package source has no stated lifetime or way to withdraw it; there is one administrator account and no written plan for its loss. | Medium | Read: [ADR-0006](../adr/0006-attested-quality-gates-and-releases.md) (the check `release-workflow-policy`); `.github/dependabot.yml`; ADR-0037 | Partly |
| G-7 | The outside audit before anyone relies on Eggkeep is a sentence and not a gate, and the threat model marks the supply chain as "implemented". | Low | Read: threat model, threat T20 | No |

**Direction.** Give the Lead a GitHub identity of its own without administrator rights. Sign certification and release tags with a hardware key that needs a touch, and let the gate check that signature. Publish the install script and the package source only from the release workflow, and state the key's fingerprint in the script. Most of this is repository settings and keys, which only the maintainer can change.

### H. The threat model, and noticing an attack

| Id | Finding | Severity | Evidence |
| :-- | :-- | :-- | :-- |
| H-1 | The threat model says it was "written before any authentication code exists". Its diagram puts the Agent, the TPM provider and the prompt inside the user's session and lets the Agent talk to the TPM. Missing from it are the PIN socket, the greeter, the login-screen settings with their root units, the polkit rules and the installation of packages. | Medium | Read: threat model, status line and diagram |
| H-2 | Four attackers are missing: a taken-over Agent, a program in the group `tss`, text that steers the Lead, and a person with a minute at an unlocked session. | Medium | Reasoned from groups B, C, D and G |
| H-3 | [Section 8](../arc42/08-security.md) says a program "sends only a hash of the website's name"; the protocol sends the name, and the window shows it. The [C4 model](../workspace.dsl) says AppArmor confines the command-line tool, which has no profile, and leaves out the login-screen settings. | Low | Read: both files |
| H-4 | Watching for attacks is not built. Only the Agent writes audit records, a failed write is ignored, and the rules that would raise an alert are an empty folder. Nobody would notice another program opening the TPM, a change to the sign-in configuration, or Eggkeep falling back to the password. Assumed: any local user can write records that look like the Agent's into the system journal. | Medium | Read: `crates/eggkeep-agent/src/audit.rs`; `security/alerts/` |
| H-5 | At start a service checks the name and mode of its AppArmor profile, not its content, and the profiles are configuration files that an upgrade may leave as they were. | Low | Read: `security/systemd/eggkeep-agent.service` |

## What is sound

- **Keys cannot be copied and cannot sign for another website.** Each passkey is wrapped by the TPM and tied to its website inside the chip.
- **Among Eggkeep's parts, only the TPM provider reaches the TPM.** The Agent is in no group that may open it.
- **A restart closes everything.** The unlock record is empty after a restart and the Agent's key cannot write it; the Agent closes every open window when it starts.
- **The virtual security key refuses the risky parts of the protocol:** a PIN of its own, reset, listing of keys, and the older protocol that sends no website name. It gives websites nothing by which to follow a person from one site to another, and it tells them truthfully whether a passkey can be copied.
- **Every passkey request takes a gesture of its own** in the code; the 60 seconds of the documents are not built.
- **The rules on the system bus are tight.** Only the Agent owns its name and sends its signals, a reset needs the person's password in their own active session, and only the Agent's service may start the prompt.
- **A user cannot loosen an administrator's rule,** and a rule file with unsafe ownership is refused.
- **The build is disciplined.** Every outside action is fixed to one commit, workflows may only read by default, contributions from forks get no secrets, and tools are fixed by their hash.
- **Failure is closed where it should be.** Without AppArmor no Eggkeep service starts, and the account password still works.

## Suggested order of work

1. **Small changes that can be undone:** the polkit rule for enrolment (D-1); `login` only from a greeter (D-3); Howdy's line removed first (D-5); a check of the seat and a summary of the change in the PIN window (A-4); a PIN of at least six digits (C-3); removal of unlock records (C-4); a limit on windows (F-2); the merge tool's list (G-5); a sandbox for the two root units (E-3).
2. **Documents that promise more than holds:** the two sentences of C-1, the three notes of D-2, the modes of F-4, and the threat model (H-1 to H-3), redrawn from the deployed files.
3. **Decisions for the maintainer that are hard to undo:** where the PIN may be typed (group A); a sign-in verdict that the TPM backs (B-1); an administration password for the TPM or a binding to the start-up state (C-1); an identity and a certification key of the Lead's own (G-1, G-2); where the install script is published from (G-4).
4. **Before anyone relies on Eggkeep:** a run on a real TPM, a profile for the greeter (E-1), watching and alerts (H-4), and the outside audit as a gate of the release.

## What this review could not establish

The live settings of the repositories on GitHub could not be read. Nothing was tried on a real TPM, camera or fingerprint reader. The defaults of fprintd and polkit on each Ubuntu release, whether a replaced Wayland socket works against KDE's running display server, and how the kernel shares a security key's traffic between several programs are assumptions, marked as such above. Some spikes and two decision records (ADR-0012 on bus names, ADR-0028 on the link to the Plasma screens) were skimmed and not read in full.

**In one sentence:** the keys themselves are well guarded, and the weak places are around them: where the PIN is typed, how much the Agent is believed, what the TPM's guess limit rests on, who may enrol a finger, and who can release code.
