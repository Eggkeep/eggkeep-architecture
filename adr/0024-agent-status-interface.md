---
type: adr
subject: The Agent answers GetStatus with the conditions that affect the caller, and shows file names to root only
artifact: adr
status: accepted
owner: "@atterdag"
concepts: [dbus, status, conditions, doctor, lock-screen, one-way-door]
tags: [adr, one-way-door, dbus, ux]
sources: ["0014-agent-bus.md", "0023-pam-module-and-login-failure.md", "https://github.com/Eggkeep/eggkeep/issues/214", "https://github.com/Eggkeep/eggkeep/issues/155", "https://github.com/Eggkeep/eggkeep/issues/156", "https://github.com/Eggkeep/eggkeep/issues/192", "https://github.com/Eggkeep/eggkeep/issues/213", "https://github.com/Eggkeep/eggkeep/issues/326"]
date: 2026-11-17
---

# ADR-0024: The Agent's status interface

## Status

Accepted, 2026-11-17, on the maintainer's decision the same day (proposed 2026-11-17). Answers [eggkeep#214](https://github.com/Eggkeep/eggkeep/issues/214), the interface behind [#155](https://github.com/Eggkeep/eggkeep/issues/155) (the offline `linuxhello-ctl status` and `doctor`, built) and [#213](https://github.com/Eggkeep/eggkeep/issues/213) (status on the login and lock screens). A new D-Bus method is a one-way door (AGENTS.md invariant 7), so it needed the maintainer's decision, which is given. Amendment accepted 2026-11-21, on the maintainer's standing approval of the lead's recommendations (proposed 2026-11-21): the conditions at a sign-in prompt, `GetPromptStatus` (see *Amendment 2026-11-21*). Amendment accepted 2026-11-22 on the same standing approval: the days of `pin-expires-soon` travel as the code's parameter (see *Amendment 2026-11-22*). Amendment accepted 2026-12-28, on the maintainer's decision the same day ([eggkeep#825](https://github.com/Eggkeep/eggkeep/issues/825); proposed 2026-12-27): a locked PIN is said before the sign-in (see *Amendment 2026-12-27*). Amendment accepted 2026-12-28, by the maintainer's merge of [pull request 207](https://github.com/Eggkeep/eggkeep-architecture/pull/207) ([eggkeep#830](https://github.com/Eggkeep/eggkeep/issues/830)): a PIN that is paused to protect the TPM (see *Amendment 2026-12-28*). Amended 2026-12-29 (accepted, option A of [eggkeep#844](https://github.com/Eggkeep/eggkeep/issues/844)): the person is told once how many wrong PINs were typed while they were away; see *Amendment 2026-12-29*. Amended 2026-12-29 a second time (accepted, option A of [eggkeep#901](https://github.com/Eggkeep/eggkeep/issues/901)): a TPM that is only software is said, and gets no new PIN; see *Amendment 2026-12-29, second part*. Amendment **proposed** 2026-12-31, not yet decided ([eggkeep#977](https://github.com/Eggkeep/eggkeep/issues/977)): a computer on which passkeys cannot work says so; see *Amendment 2026-12-31*.

## Context

`linuxhello-ctl status` and `doctor` read the policy files and report conditions: `policy-pin-only`, `context-unsatisfiable: <context>`, `status-fact-unreadable: the state directory`. Each has a stable code, a severity and one fixed sentence, and `status` never prints a file name. That works offline, for an administrator, from the files alone. It cannot say what only the running Agent knows (the PIN is locked for this user, the TPM is unavailable), and a user at the login or lock screen cannot read the admin policy directory at all. The screens need the same conditions from the Agent, over the bus, scoped to the person looking.

The bus policy lets any user call the Agent's methods and **denies reading properties** (checked on a real system bus by the confinement run), so a `Status` property is not available without changing that rule.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. A method `GetStatus` that returns the caller's conditions** | One call; answers from what the Agent knows; scoped by the caller's uid like every other call; no change of bus policy | A new method on the interface |
| B. A property with `PropertiesChanged` | Change notification for free | The bus policy denies property reads; opening it widens the policy for every user |
| C. Each client computes status from the files, as `linuxhello-ctl` does | No new method | A user cannot read the admin layers, and no client knows the lock or TPM state |

## Decision

**Option A.**

1. **The method.** `GetStatus()` on `io.github.LinuxHello.Agent1` returns `a(sss)`: a list of conditions, each `(code, severity, sentence)`. An empty list means nothing to report. It always answers a caller whose uid the bus gave, whatever is wrong: a fault is a condition, not an error. A caller without a readable uid is refused like every other call (P-02).
2. **Whose conditions.** Those that affect the caller: the caller's own policy layer and PIN lock, and machine-wide faults that change what the caller can do (an admin policy that failed to load, a context that cannot be satisfied, the TPM unavailable). It never names another user and never says whether another user exists.
3. **Codes.** A closed, stable set of lowercase words in kebab case, optionally followed by one parameter from a closed set (a context name such as `login`, `unlock`, `sudo`). A code is never renamed; a new one is an additive change. A client that does not know a code shows the sentence. The first codes are those of `linuxhello-ctl status`; `tpm-locked` follows with #215.
4. **Severity.** One of `info`, `warning`, `severe`. `severe` is the word `linuxhello-ctl` prints today.
5. **Sentence.** One fixed English sentence per code, written for the user. It carries no file name, no path and no text from any file; a number the Agent computes (minutes of lockout) is the one thing that may vary. A client may translate by code.
6. **File names.** `GetStatusDetails()` returns `a(ssss)`: the same conditions plus a fourth field with the detail the loader gives (the file and what is wrong with it). Only root may call it (uid 0, from the bus credentials); any other caller is refused with the same `AccessDenied` as for any request that is not theirs. `GetStatus` never carries the detail field, so no caller learns a path by omission or by error text.
7. **Health call (#192).** `GetStatus` is the Agent's health call. Liveness stays the standard `org.freedesktop.DBus.Peer.Ping`, which the watchdog of #191 already uses. `linuxhello-ctl status` calls `GetStatus` when the Agent answers and falls back to the offline files when it does not; the fallback adds `agent-unreachable` (severe), a condition **the client** computes, never the Agent.
8. **Errors and version (#156).** `GetStatus` follows the error names and the capability call decided for #156; it adds none of its own. The capability list names `GetStatus` and `GetStatusDetails`.
9. **No signal in this decision.** A client calls `GetStatus` when it shows the screen and after the restart rule (`linuxhello_dbus::restart`). A `StatusChanged` signal can be added later without breaking anything; it would carry no payload and be unicast.
10. **Tests the code will name:** `status_is_scoped_to_the_caller`, `status_never_carries_a_file_name`, `status_details_are_for_root_only`, `status_codes_are_a_closed_set`, and a bus test that a user and root get the answers above.

### Amendment 2026-11-20 (accepted): two codes for the PIN path, `tpm-dictionary-limit-low` and `tpm-cleared`

Point 3 left "the exact list of codes" open and said a new code is an additive change. The PIN path now reports two more, and codes cannot be renamed once shipped, so this fixes them.

In plain words: the Trusted Platform Module (TPM, the chip that keeps the keys) has two properties that a person using a PIN should be told about. It locks every key after a number of wrong tries counted for all users together, so Linux Hello keeps its own limit below that number; when it has had to lower the limit, `GetStatus` says so. And when the chip was cleared or replaced, the key that the user's PIN opens is gone with it, so the PIN can no longer be used; `GetStatus` says that too, without anyone typing a PIN to find out.

1. **`tpm-dictionary-limit-low`**, severity `warning`. Reported to every user while the Agent runs with a limit lowered because of the TPM's: "The TPM locks every PIN after N wrong tries, so Linux Hello allows only M wrong PINs before its own lockout." N is the TPM's number and M the Agent's. The Agent reads the TPM's number once, when it starts. It carries no detail.
2. **`tpm-cleared`**, severity `severe`. Reported to a user who has a PIN record when the TPM does not hold the key of that record: "The TPM no longer holds the key that your PIN opens (it was cleared or replaced), so your PIN cannot be used until your enrolment is reset." The check asks the TPM provider to load the user's wrapped root key without a PIN. A cleared TPM has a new storage seed, so the wrapped key fails its integrity check; that counts nothing in the TPM's attempt counter. A damaged record gives the same answer, and the sentence says "cleared or replaced" because the check cannot tell these apart.
3. **What is not claimed.** If the provider cannot be reached, or the user has no record, nothing is reported: an unknown answer is not a cleared TPM. A user sees only their own condition (point 2 of the ADR).
4. **What the user can do.** Until the reset of [ADR-0003](0003-destructive-reset.md) is built, the sentence says the enrolment must be reset; the way to do that is the administrator's.
5. **`doctor`.** `linuxhello-ctl doctor` reads files and runs no PIN probe, so it does not report `tpm-cleared`; `status` does, by the Agent's answer. A `doctor` that reports it for every user would need the Agent's root-only details call and is left for a later change.
6. **Tests the code names:** `status_says_when_the_tpm_lowered_the_pin_limit`, `status_says_when_the_tpm_no_longer_holds_the_pin_key`, `a_key_from_a_tpm_that_was_cleared_is_told_apart_from_a_wrong_pin`, `a_pin_key_that_the_tpm_does_not_hold_is_told_apart_from_a_key_that_it_does`, `a_provider_that_is_not_there_claims_nothing_about_the_key`.

### Amendment 2026-11-21 (accepted): the conditions at a sign-in prompt, `GetPromptStatus`

The maintainer asked that the login screen and the lock screen show what Linux Hello knows about the person signing in, not only `linuxhello-ctl status` ([#213](https://github.com/Eggkeep/eggkeep/issues/213)). This amendment decides how those screens get the conditions.

In plain words: when someone signs in, the program that asks for the PIN is the PAM module, the piece that the login screen, the lock screen and `sudo` load to check a person ([ADR-0023](0023-pam-module-and-login-failure.md)). Pluggable Authentication Modules (PAM) is the Linux system that lets these programs ask a module instead of checking passwords themselves. A PAM module can hand the screen a line of text to show, and every login screen and lock screen already shows such lines. So the module asks the Agent what to say about the person signing in, and passes it on. When the TPM no longer holds the user's key, the lock screen then says "The TPM no longer holds the key that your PIN opens…" above the password field, instead of leaving the person to guess why the PIN fails.

`GetStatus` cannot do this. It answers for the caller, and the caller here is not the person: the login screen runs the module as root, and `sudo` is a program that runs as root too. `GetStatus` would describe root's conditions.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. A method `GetPromptStatus(prompt_id, context)` that answers for the prompt's user, to the program that opened the prompt** | Uses the access rule every prompt call already has; the Agent decides what may be shown before and after sign-in; works on every screen through PAM's text lines | A new method on the interface |
| B. Root may call `GetStatus` for any user | No new method | Every root process learns every user's conditions, which nothing needs; the filtering for "before sign-in" would be on each client |
| C. A part inside Plasma's login and lock screens that calls the Agent | Could show the conditions with icons and layout | Two Plasma parts to build and confine before anything is shown; nothing for `sudo` or a text console |

**Option A.** Option C can be added later for a richer layout; it would call the same method.

1. **The method.** `GetPromptStatus(s prompt_id, s context)` on `io.github.LinuxHello.Agent1` returns `a(sss)`, the same `(code, severity, sentence)` as `GetStatus`, with the same codes and sentences. The capability list names it.
2. **Who may call it.** Only the connection that opened the prompt, for a prompt that has a user, exactly as for `Authenticate`. Anything else is `Denied`, with one text for all, so nothing is told about other prompts. `context` must be one of the four contexts (`login`, `unlock`, `sudo`, `session`), or the call is `InvalidArgument`.
3. **Whose conditions.** Those of the prompt's user (the uid given to `OpenPrompt`), not the caller's.
4. **Before the person has signed in,** only the conditions that explain why Linux Hello may not be able to sign them in: `policy-pin-only`, `context-unsatisfiable: <context>` for this prompt's context only, `pin-lock-damaged` and `tpm-cleared`. Anyone at the screen who types a user name could learn these, so this list is kept to what that person would find out anyway by trying. The PIN lock is not in it, because the `Result` signal already says how long the lock lasts (`locked-out`, with the seconds) the moment a PIN is tried. `tpm-dictionary-limit-low` is a note for the administrator and is not shown at a prompt.
5. **After the prompt's result is `success`,** `pin-expires-soon` and `pin-expired` as well. How old a person's PIN is is told only to someone who just proved to be that person.
6. **The PAM module** calls `GetPromptStatus` once after `OpenPrompt`, and once more after a `success` before `ClosePrompt`. It shows each sentence as a PAM text message: `PAM_ERROR_MSG` for `severe`, `PAM_TEXT_INFO` otherwise. A call that fails or passes its deadline (the call deadline of the amendment of 2026-11-21 to ADR-0023, 2 s) is ignored: the status never changes the answer of the sign-in and never adds a question. `sudo` calls PAM silently by default, so `sudo` shows nothing; `linuxhello-ctl status` is the place to look there.
7. **What the screens show is not checked here.** That SDDM, the login screen of Plasma, and the Plasma lock screen display PAM text messages is what their documentation and source say. It is an assumption until the maintainer's test of the prototype on a real desktop confirms it; the test VM checks the messages at the PAM conversation, through pamtester.
8. **Tests the code will name:** `prompt_status_answers_for_the_prompts_user`, `prompt_status_is_only_for_the_prompts_opener`, `prompt_status_before_sign_in_says_only_why_it_may_fail`, `prompt_status_tells_the_expiry_only_after_success`, `prompt_status_names_only_this_context`, and in the PAM module `the_conditions_are_shown_as_pam_messages`, `a_failed_status_call_changes_nothing`.

### Amendment 2026-11-22 (accepted): the days of `pin-expires-soon` travel in the code

A screen shows a condition in its own words, picked by the condition's code, and leaves the English sentence aside (point 5): the settings page of System Settings says "Your PIN expires in 5 days" in the person's language, with a button that opens the PIN section, and not the Agent's sentence that tells them to run `linuxhello-ctl pin change`. For `pin-expires-soon` that is not possible today, because the number of days is only inside the sentence, and a client that wants it must take the sentence apart. A sentence is free text: the day it is reworded, every client that parses it breaks ([#326](https://github.com/Eggkeep/eggkeep/issues/326)).

Point 3 already gives a code one optional parameter, written after the code as `: ` and the value, as in `context-unsatisfiable: login`. This amendment uses that form for the days.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. The days as the code's parameter: `pin-expires-soon: 5`** | The reply keeps its shape `a(sss)`; the form exists already; a client that knows only the base code still finds it | The parameter of one code is a number, of another a context name; each client must know which |
| B. A fourth field with named values, `a(sssa{sv})` | Room for any number of values per condition | A new method or a changed reply shape, for one number |
| C. A separate call for the PIN's age | Exact data | A second call for something `GetStatus` already reports; the settings page needs one anyway for whether a PIN is set ([#313](https://github.com/Eggkeep/eggkeep/issues/313)), which is a separate question |

**Option A.**

1. **The code.** `pin-expires-soon` is reported as `pin-expires-soon: <days>`, where `<days>` is the whole number of days left, rounded up, at least `1`, written in decimal digits with no sign and no leading zero. It is the same number that the sentence says. The sentence stays as it is, for clients that show it.
2. **The base code.** The part before `: ` is the code of the closed set, as for `context-unsatisfiable`. A client compares the base code to decide what a condition is, and reads the parameter only for the codes whose parameter it knows. A code without `: ` has no parameter.
3. **Which codes have which parameter.** `context-unsatisfiable` has a context name (one of `login`, `unlock`, `sudo`, `session`, or `other`); `pin-expires-soon` has a number of days. No other code has a parameter. Giving one to another code (for example the minutes of `pin-locked`) is an additive change by a later amendment; until then a client takes its number from nowhere but the parameter, never from the sentence.
4. **Where it applies.** `GetStatus`, `GetStatusDetails`, `GetPromptStatus` and `linuxhello-ctl status` report the same code. The PAM module shows each condition once by its full code, so this changes nothing there.
5. **Compatibility.** The code had no parameter in the version that the prototype shipped. No released client matched on it, so this is the last moment at which the change is free; from the first release on, the form above is fixed.
6. **Tests the code names:** `pin_expires_soon_carries_the_days_as_its_parameter` (the Agent), `a_client_reads_the_days_without_parsing_the_sentence` (a client splits the code and gets the number), and `status_codes_are_a_closed_set` compares base codes.

### Amendment 2026-11-29 (accepted): the watchdog asks the Agent's own interface, not `Peer.Ping`

The Agent runs under a *watchdog*: systemd, the service manager, restarts it when it stops saying it is alive. Before each "alive" message the Agent checks that its own bus loop still answers, by calling itself over D-Bus. Decision 7 above chose `org.freedesktop.DBus.Peer.Ping` for that check. A test showed that zbus, the D-Bus library the Agent uses, answers `Peer.Ping` without touching the Agent's interface. So a call that hangs while holding the interface, such as a `&mut self` handler stuck on a slow TPM provider or fprintd, would stall every sign-in and still look alive, and the Agent would never be restarted (the review's finding R-20, [eggkeep#362](https://github.com/Eggkeep/eggkeep/issues/362)).

**Decision.** The watchdog's check calls `GetCapabilities`, an interface method that takes no argument, reads no file and needs the interface like every other call. When the interface is held, the check gets no answer within the watchdog interval, systemd's ping is missed, and the Agent is restarted. `Peer.Ping` stays the liveness check for clients: the Agent Link and `linuxhello-ctl` still use it to ask whether the Agent is on the bus at all.

**Consequences of the amendment.** A handler that holds the interface for longer than the watchdog interval now restarts the Agent, which ends the sign-in attempts in progress. That is the intended trade: a stuck Agent is worse than a restarted one.

### Amendment 2026-12-27: a locked PIN is said before the sign-in

**In one sentence:** `GetPromptStatus` names `pin-locked` also before the person has signed in, so that the PAM module can ask for the account password at once instead of a PIN.

Point 4 of the amendment of 2026-11-21 leaves the PIN lock out, because trying a PIN tells it. The maintainer has decided that a locked PIN leads to the account password at once ([ADR-0023](0023-pam-module-and-login-failure.md), amendment of 2026-12-27, second part). KDE's lock screen can only do that when the module knows it before it asks: that screen empties its field only between two attempts.

- **What becomes easier.** Nobody types a PIN that cannot be right, and the lock screen starts at the password with an empty field.
- **What becomes harder to keep private.** Somebody at the screen who types a user name sees that this user's PIN is locked, and for how many minutes, without trying a PIN. They could learn the same by trying one PIN. Nothing else about the user is said.

The lock stops only the PIN: a finger or a face still signs the person in where the policy allows it. ADR-0023 says how the module asks then.

**Alternative, not chosen:** keep point 4, and let the module try the typed text as a PIN first. Then a text typed at the lock screen while the PIN is locked, possibly the account password, goes to the Agent first, and has to be sent a second time.

### Amendment 2026-12-28: a PIN that is paused for the TPM's sake is said, and so is the way there

**In one sentence:** when too many wrong PINs were typed on the computer, Linux Hello pauses every PIN before the security chip locks itself, and two new codes let every screen say why, for how long, and how close it is.

Status of this amendment: accepted 2026-12-28, by the maintainer's merge of [pull request 207](https://github.com/Eggkeep/eggkeep-architecture/pull/207), for [eggkeep#830](https://github.com/Eggkeep/eggkeep/issues/830). Built in [linux-hello pull request 847](https://github.com/Eggkeep/eggkeep/pull/847), for sign-ins, the settings pages and the window that asks for a passkey, and tested with a software TPM, not yet at a real lock screen or with a hardware TPM; the warning that pops up on the desktop is not built ("What stays open" below). The maintainer agreed to the pause at half of the tries on 2026-12-28.

**Why.** The Trusted Platform Module (TPM, the chip that keeps the keys) counts wrong PINs for the whole computer. A right PIN does not lower that count; only time does, on the tested computer by one try every two hours. At its limit, there 32 tries, the chip refuses every PIN until it has forgotten a try. Linux Hello therefore already stops asking the chip one try before the limit. But it says nothing about it: on a real computer the settings page refused the right PIN and blamed the administrator, `sudo` and the lock screen could not say that the PIN was right but not checked, and the overview showed no problem.

There is a second way to get there. Linux Hello's own lock counts the wrong PINs of one person and starts again after that person's right PIN. Somebody who types two wrong PINs at a colleague's keyboard now and then is never stopped by it, while the chip keeps counting.

**The pause.** Once the chip has counted half of its tries, rounded up (16 of 32), the Agent, the Linux Hello system service, checks no PIN any more, for anybody on this computer. The second half stays in reserve for the owner ([ADR-0027](0027-settings-page-calls.md), amendment of 2026-12-28 on the paused PIN). The stop one try before the limit stays behind it, in the TPM provider, the part of Linux Hello that talks to the chip.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. Two codes of their own, `pin-paused` and `pin-pause-near`** (chosen) | Each screen can say the real reason and what to do; a screen that does not know the code shows the sentence | Two more names that cannot be taken back |
| B. Report the pause as `pin-locked` | No new name | It says "your PIN is locked" to a person who typed no wrong PIN, and cannot say why |
| C. Say it only after a PIN was tried | Nothing before the sign-in | People type a right PIN that is not even checked, and see it refused |

**Option A,** in these parts:

1. **`pin-paused: <minutes>`**, severity `warning`. The PIN is paused for the caller. The parameter is the longest time until the count is below half again, in whole minutes, rounded up, at least `1`, written like the days of `pin-expires-soon`. The sentence: "Your PIN is locked for your protection. Too many wrong PINs were typed on this computer. A few more could lock its security chip for a long time. You can use your PIN again in at most N minutes. To unlock it now, use your account password." When the account password cannot end the pause any more, the last sentence is left out. This is the text proposed on eggkeep#830 after the maintainer's words, with two changes: "a long time" instead of "a whole day", because the time differs from chip to chip, and "at most" instead of "about", for the reason in point 2.
2. **Why "at most".** The chip says how many wrong tries it has counted and how often it forgets one, but not when it last forgot one. The time is therefore the number of tries above the last allowed one, multiplied by that interval. A chip that has locked itself, because another program used it wrongly, forgets tries at the same pace, so the time is computed in the same way. *Corrected on 2026-12-28:* this record first said that such a lock lasts the chip's recovery time, a whole day on the tested computer. That time is about the chip's own administration password only ([ADR-0036](0036-tpm-forgets-a-wrong-pin-after-ten-minutes.md)).
3. **`pin-pause-near: <tries>`**, severity `warning`. No PIN is paused yet, but fewer wrong tries are left before the pause than one person is allowed before their own lock. The parameter is the number left, at least `1`. The sentence: "Many wrong PINs were typed on this computer. After N more, every PIN on it is paused for a while."
4. **Who is told.** Both codes are reported to a person who has a PIN. They speak of "this computer" and name nobody, because the chip counts for all users together.
5. **Before the sign-in,** `GetPromptStatus` names both. The PAM module, the part of Linux Hello inside the login screen, the lock screen and `sudo`, then treats `pin-paused` as it treats `pin-locked`: it asks for no PIN, still takes a finger or the face where they can be used, and takes what is typed as the account password ([ADR-0023](0023-pam-module-and-login-failure.md), amendment of 2026-12-27, second part). Somebody at the screen thereby learns that many wrong PINs were typed on this computer, and not by whom or for which account.
   After a restart there is less to choose from: no finger and no face is accepted until the PIN has been typed once ([ADR-0029](0029-biometric-unlock-tpm-policy.md), amendment of 2026-12-28). While the PIN is paused then, the account password is the only way to sign in, and the screen names nothing else.
6. **A PIN that arrives during the pause** is not checked and does not count. The `Result` signal says `locked-out` with the seconds, a word that every client knows already. It is never reported as a wrong PIN.
7. **When the chip's count cannot be read,** neither code is reported, and the provider's own stop decides as it does today. An unknown answer is not a pause.
8. **The offline `linuxhello-ctl doctor`** reads files only and reports neither code, as for `tpm-cleared`.
9. **A save that failed without a reason** says on the settings pages that the reason is not known. It does not blame the policy or the administrator.

**What stays open.** The maintainer also wants a warning that pops up on the desktop when half of the tries are used. Nothing of Linux Hello runs all the time in the desktop session today, so which program shows it needs a decision of its own. The link to a page that explains the pause goes into the settings pages and that warning, never onto the lock or login screen.

Tests the code will name: `a_held_back_pin_is_not_reported_as_wrong`, `a_held_back_pin_is_said_before_the_sign_in`, `a_save_without_a_reason_blames_nobody`, `the_pin_is_paused_at_half_of_the_tpms_tries_rounded_up`, `a_paused_pin_is_never_sent_to_the_tpm`, `the_pause_names_no_user`, `an_unreadable_tpm_count_claims_no_pause`, `pin_paused_carries_the_minutes_as_its_parameter`.

- **What becomes easier.** A person whose right PIN is refused reads why, how long it lasts and what to do. Nobody has to think of clearing the chip, which would delete their passkeys.
- **What becomes harder.** One person's wrong PINs now pause the PIN for everybody on the computer after half of the tries, not only just before the limit. A chip that allows very few tries pauses early: with a limit of four, after two wrong PINs.

### Amendment 2026-12-28, second part: the first unlock after a start needs the PIN, and the screens say so

**In one sentence:** a new code, `pin-first`, tells a sign-in screen that the computer was started and that a finger and the face do not count until the PIN was typed.

Accepted 2026-12-28 as the consequence of point 5 of the amendment of [ADR-0029](0029-biometric-unlock-tpm-policy.md) of the same day, which the maintainer accepted: "people are told". A new code is an additive change (point 3 of the decision).

**Why.** After each start of the computer only the PIN signs a person in. Somebody who touches the fingerprint sensor then, as on every other day, gets no answer. Without a word that looks like a broken sensor.

1. **`pin-first`**, severity `info`. The sentence: "This computer was started again. Type your PIN once. After that, your finger and your face work again."
2. **When.** Only before the sign-in, in `GetPromptStatus`, and only for a person who has a PIN and in a context whose policy allows a finger or the face. Whether the PIN was typed is asked of the TPM each time. When the TPM does not answer within a moment, the code is left out: the screen must not wait for it, and the methods that the Agent offers are right in any case.
3. **Not while the PIN is locked or paused.** The screen then asks for the account password, and "type your PIN" would send the person the wrong way.
4. **What it gives away.** Somebody at the screen learns that nobody has signed in with this person's PIN since the start. The login screen of a computer that was just started says as much.

Tests the code will name: `after_a_start_the_prompt_says_that_the_pin_comes_first`, `pin_first_is_not_said_for_a_locked_pin`, `pin_first_is_said_only_where_a_finger_or_a_face_would_count`.

### Amendment 2026-12-29: the person hears that somebody typed wrong PINs

Accepted, 2026-12-29, on the maintainer's decision the same day (option A of [eggkeep#844](https://github.com/Eggkeep/eggkeep/issues/844)). Built in [linux-hello pull request 884](https://github.com/Eggkeep/eggkeep/pull/884). Tried with packages in virtual machines: the notification with Ubuntu 24.04 and 26.04, the line on the settings page with 26.04.

**In one sentence:** after the next sign-in Linux Hello says once how many wrong PINs were typed for this person and when, and the settings page keeps the line until the person has seen it.

**Why.** Today only the system's log knows. A right PIN clears the count, so an owner who comes back finds a locked PIN without a reason, or never learns that somebody tried.

1. **What the Agent keeps,** beside the count of the PIN lock: how many wrong PINs were typed for the person since they were last told, and the times of the first and the last. Never what was typed. A right PIN does not clear it when there were three or more; one or two before the right one were the person's own slip, and they must not add up over the weeks.
2. **The code `wrong-pins: <number>,<first>,<last>`** in `GetStatus`, from **three** wrong PINs on, so that a slip of one's own is not reported. The times are seconds since 1 January 1970. The sentence: "Somebody typed 8 wrong PINs for your account." It has no times, because the Agent does not know the person's time zone: the settings page writes the times from the code ("between 12:05 and 12:20"), and the notification says how long ago the last one was. Its severity is `warning` until the person was told and `info` after that.
3. **Two calls without an argument,** for the caller's own record: `WrongPinsTold()`, by the notification once it was shown, and `WrongPinsSeen()`, by the button *OK* on the settings page. The second one deletes the record. It is also deleted after 30 days.
4. **Only for the signed-in person,** about their own PIN. The code is never in `GetPromptStatus`, so nobody reads it at the login or the lock screen, and no other account learns of it.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. A notification once, and a line on the settings page** (chosen) | The person learns of it without looking for it | Their own typing mistakes are reported too, from three on |
| B. Only the line on the settings page | Quiet | Hardly anybody looks there |
| C. Only the log, as before | Nothing to build | Tries at the PIN stay unseen |

**What this does not promise.** A program that runs as the person can call `WrongPinsSeen()` and so hide the line. The system's log keeps the record. Wrong PINs that were never sent to the Agent, such as an account password typed at the login screen in place of a PIN, may be counted as wrong PINs.

**Tests:** `wrong_pins_are_told_after_a_right_one`, `two_wrong_pins_are_not_reported`, `the_record_holds_no_pin`, `nobody_else_learns_of_wrong_pins`, `the_sign_in_screens_say_nothing_of_wrong_pins`, `seen_wrong_pins_are_forgotten`, `slips_of_ones_own_do_not_add_up`.

### Amendment 2026-12-29, second part: a TPM that is only software is said, and gets no new PIN

Accepted, 2026-12-29, on the maintainer's decision the same day (option A of [eggkeep#901](https://github.com/Eggkeep/eggkeep/issues/901)). Built for [eggkeep#898](https://github.com/Eggkeep/eggkeep/issues/898).

**In one sentence:** where the rules ask for a real security chip, which they do unless an administrator says otherwise, Linux Hello sets no new PIN on a chip that is only a program, and says why.

**Why.** The Trusted Platform Module (TPM) is a chip that keeps keys so that no program can copy them. A virtual machine often has one that is only a program on its host, and that protects a key only as well as the host does. The policy setting `require_hardware_tpm` promised to refuse such a TPM, and nothing did. An administrator who relied on it had protection that was not there.

1. **Who decides what the TPM is.** The TPM provider reads the maker and the model that the TPM names, and answers the Agent with yes or no. Only marks that were checked count as software: maker `IBM` with model `SW   TPM`, which is what swtpm answers, the software TPM that QEMU and libvirt use on Linux; and the names `SIM0` to `SIM7` and `TST0` to `TST7`, which the [vendor ID registry of the Trusted Computing Group](https://trustedcomputinggroup.org/wp-content/uploads/TCG-TPM-Vendor-ID-Registry-V1.08-pub.pdf) (version 1.08, section 4.2) keeps for simulators and tests. A maker's name alone is no mark: IBM, Microsoft and Google each have one name there, for programs and for chips alike.
2. **What is refused.** `SetPin`, the call that sets a person's first PIN, ends with the result `failure` and the new reason `software-tpm`. If the TPM does not say what it is, no PIN is set either. The reason is an addition to a closed set, which the interface allows ([ADR-0014](0014-agent-bus.md)).
3. **What is not refused.** A PIN that is already set keeps working and can be changed, and passkeys keep working. An update therefore locks nobody out.
4. **The code `software-tpm`** in `GetStatus`, severity `warning`, while the setting is on and the TPM is software. A person without a PIN reads that none can be set and which setting allows it; a person with one reads that their keys are protected less, and that the PIN keeps working. If the TPM cannot be asked, the status claims nothing.
5. **Who can allow it.** Only an administrator, with `require_hardware_tpm = false` in a policy file. A person cannot do it for themselves, because their own settings can only make the rules stricter ([ADR-0018](0018-user-policy-layer.md)).

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. Refuse a new PIN; warn where one is set** (chosen) | The setting does what it says, and an update locks nobody out | Virtual machines need one line of policy first |
| B. Refuse every use, also of a PIN that is set | The strictest reading of the setting | After the update, PIN and passkeys stop in every virtual machine that uses them |
| C. Warn only | Nobody is stopped | The setting still promises more than it does |

**What this does not promise.** The TPM names itself, so whoever controls the host of a virtual machine can make it lie: the check finds a mistake, not an attacker. The software TPMs of VMware, Hyper-V and cloud providers are not recognised, because how they name themselves was not checked; they count as hardware.

**Tests:** `no_new_pin_on_a_software_tpm`, `a_tpm_that_does_not_say_what_it_is_gets_no_new_pin`, `an_administrator_can_allow_a_software_tpm`, `a_person_cannot_allow_a_software_tpm_for_themselves`, `a_pin_that_is_set_can_be_changed_on_a_software_tpm`, `status_says_why_a_software_tpm_gets_no_pin`, `status_warns_of_a_software_tpm_where_a_pin_is_set`, `a_software_tpm_says_that_it_is_one`.

### Amendment 2026-12-31 (proposed): a computer on which passkeys cannot work says so

Proposed, 2026-12-31. The maintainer has not decided yet, and nothing of this is built. It is the open part of [eggkeep#977](https://github.com/Eggkeep/eggkeep/issues/977).

**In one sentence:** when Eggkeep cannot create a person's virtual security key, a new code, `passkeys-unavailable`, says that no website will find a passkey, and why.

**Why.** A passkey is a key that signs a person in to a website in place of a password. A browser finds Eggkeep's passkeys through a *virtual security key*: a security key that exists only in software and looks to the browser like one in a USB port. The helper `eggkeep-ctap`, a small service of Eggkeep, creates it with `uhid`, a module (a part that can be loaded) of the Linux kernel ([ADR-0030](0030-uhid-helper-names-and-agent-link.md)). The small kernel that Ubuntu 24.04 uses in virtual machines comes without that module. Passkeys then do not work, and nothing says so: the services run, `eggkeep-ctl status` finds nothing wrong, and the browser behaves as if no key existed. This was met on 2026-12-31 while the first release was tested.

**The proposal,** in these parts:

1. **`passkeys-unavailable: <reason>`** in `GetStatus`, the call with which the settings page and `eggkeep-ctl status` ask the Agent what is wrong. The severity is `warning`. The reason is one of two words:
   - `no-module`: the kernel has no `uhid`. The sentence: "Passkeys do not work on this computer, because its Linux kernel has no uhid module. Eggkeep needs it to show browsers a security key."
   - `other`: the key could not be created for another reason. The sentence: "Passkeys do not work now, because Eggkeep could not create its security key. The system's log says why."
2. **How the Agent knows.** It asks the helper for the key whenever a person's session comes to the front, and today it drops a refusal. It keeps the last answer for each person instead, and forgets it once a key was created. The Agent does not look at the kernel or at a file itself, so its confinement does not change.
3. **How the helper says which it is.** It answers `CreateKey` with `Unavailable` today. When the module is missing it answers with a new error name, `NoKernelModule`. Error names are a closed set to which names may be added ([ADR-0014](0014-agent-bus.md)). An Agent that does not know the name reports `other`.
4. **What is not claimed.** While the person's session is not in front, or the helper has not been asked, nothing is reported. An unknown answer is not a fault.
5. **Not at a sign-in.** `GetPromptStatus` never names the code, because passkeys have no part in opening the session.
6. **No message on the desktop.** After a sign-in only `severe` conditions, and a few about the PIN, are shown there. In a virtual machine that nobody uses for passkeys, a message at every sign-in would be a nuisance.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. A code of its own** (recommended) | The person sees the reason where they look for it: on the settings page and in `eggkeep-ctl status` | Two more names, a code and an error, that cannot be taken back |
| B. Only a line in the system's log ([eggkeep#980](https://github.com/Eggkeep/eggkeep/issues/980)) | No new name | Only somebody who reads logs finds it |
| C. The installation refuses to install without the module | Nobody is left with half of Eggkeep | The PIN, the finger and the face work without the module and would be refused too; a kernel update can remove the module later |

- **What becomes easier.** Somebody whose browser finds no passkey reads the reason in one place, and a report to the project holds it, because the guide for testers asks for the output of `eggkeep-ctl status`.
- **What becomes harder.** The Agent keeps one more fact for each person, and the code and the error name are fixed from the first release that has them.

Tests the code will name: `status_says_that_the_kernel_has_no_uhid_module`, `status_says_when_the_security_key_could_not_be_created`, `a_key_that_was_created_ends_the_report`, `a_key_that_was_not_asked_for_claims_nothing`, `the_sign_in_screens_say_nothing_of_passkeys`.

## Consequences

**Easier:** the login and lock screens, the Settings page and `linuxhello-ctl` show one set of conditions with one vocabulary; a user sees what concerns them and nothing about anyone else; the interface stays additive.

**Harder:**

- Every condition now has two producers: the offline files (`linuxhello-ctl`) and the running Agent. They must keep the same codes and sentences; one table in `linuxhello_dbus` is the source for both.
- The sentences are English only; a translation is the client's job by code.
- Without a signal, a screen that stays open shows stale status until it asks again.
- `GetStatusDetails` is a second method to confine; it needs the same bus-policy and profile coverage as the first (both are on the interface the profile already names).

Not decided here: the exact list of codes beyond the three above and the lockout seconds in `tpm-locked`. Which codes carry a parameter, and which kind, is decided in the amendment of 2026-11-22. How the greeter and the lock screen get the conditions is decided in the amendment of 2026-11-21 (`GetPromptStatus`); a richer layout inside Plasma is not.
