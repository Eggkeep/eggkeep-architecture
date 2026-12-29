---
type: adr
subject: The Agent calls that the System Settings page needs to show the PIN, enrol and remove fingers and the face, and reset after a forgotten PIN
artifact: adr
status: accepted
owner: "@atterdag"
concepts: [dbus, settings, kcm, fprintd, howdy, polkit, reset, enrolment, one-way-door]
tags: [adr, one-way-door, dbus, ux, security]
sources: ["0003-destructive-reset.md", "0014-agent-bus.md", "0015-face-capture-and-enrolment.md", "0021-pin-transport.md", "0023-pam-module-and-login-failure.md", "0024-agent-status-interface.md", "0026-clients-reach-the-agent-directly.md", "../notes/ui-proposals-2026-11.md", "https://github.com/LinuxHello/linux-hello/issues/312"]
date: 2026-11-22
---

# ADR-0027: The Agent calls of the settings page

## Status

Accepted, 2026-11-22, on the maintainer's standing approval of the lead's recommendations (proposed 2026-11-22). Answers [linux-hello#312](https://github.com/LinuxHello/linux-hello/issues/312). New D-Bus methods and signals cannot be taken back once a client uses them (invariant 7 of `linux-hello`'s AGENTS.md), so their shapes are decided here before the code. Built and tested, with stand-ins for the fingerprint reader and the camera. The implementation issues were [#313](https://github.com/LinuxHello/linux-hello/issues/313) (the PIN's state), [#314](https://github.com/LinuxHello/linux-hello/issues/314) (fingerprints), [#315](https://github.com/LinuxHello/linux-hello/issues/315) (the face) and [#316](https://github.com/LinuxHello/linux-hello/issues/316) (the reset). Amended 2026-12-22 (accepted, option A of [linux-hello#634](https://github.com/LinuxHello/linux-hello/issues/634)): the call `ListPasskeyWebsites`; see *Amendment 2026-12-22*. Two amendments accepted 2026-12-27, on the maintainer's decision the same day (option A on [linux-hello#794](https://github.com/LinuxHello/linux-hello/issues/794)), and built: deleting a finger or the face needs the PIN ([linux-hello#787](https://github.com/LinuxHello/linux-hello/issues/787)), and the account password ends a PIN lock early, once ([linux-hello#792](https://github.com/LinuxHello/linux-hello/issues/792)). Amendment accepted 2026-12-28, on the maintainer's decision the same day ([linux-hello#827](https://github.com/LinuxHello/linux-hello/issues/827)): one PIN opens a round of changes to the fingers and the face, and a new finger is tested (see *Amendment 2026-12-28*). Amendment accepted 2026-12-28, by the maintainer's merge of [pull request 207](https://github.com/LinuxHello/linux-hello-architecture/pull/207) ([linux-hello#830](https://github.com/LinuxHello/linux-hello/issues/830)), and built: the account password ends a paused PIN once (see *Amendment 2026-12-28, second part*). Amended 2026-12-29 (accepted, option A of [linux-hello#874](https://github.com/LinuxHello/linux-hello/issues/874)): the pages ask for the PIN in the passkey window; see *Amendment 2026-12-29*. Amended 2026-12-29, second part (accepted, option A of [linux-hello#802](https://github.com/LinuxHello/linux-hello/issues/802)): KDE's administrator window takes the PIN or a finger, except for what needs the account password; see *Amendment 2026-12-29, second part*.

## Context

Linux Hello will have a page in KDE's System Settings, next to the Users page, where a person sets their PIN, adds and removes fingers, records their face, chooses where each method may be used, and starts over when they have forgotten their PIN. The maintainer chose its layout in the [UI proposals of November 2026](../notes/ui-proposals-2026-11.md) (settings proposal A).

The page may not run a program to do any of this ([ADR-0026](0026-clients-reach-the-agent-directly.md)): not `fprintd-enroll`, the command that enrols a finger with fprintd (the Linux service that reads fingerprint sensors), not `howdy add`, the command that records a face for Howdy (the Linux program that recognises a face with an infrared camera), and not `linuxhello-ctl`. It talks only to the Agent, the Linux Hello system service, over the Agent's D-Bus interface `io.github.LinuxHello.Agent1` (D-Bus is the message service that desktop programs use to call each other), and it sends a PIN only over the Agent's PIN socket ([ADR-0021](0021-pin-transport.md)). Running a program would be slower, would let whoever controls `PATH` choose what runs, and would put a second program between the page and the Agent.

The Agent already answers most of what the page shows: the conditions (`GetStatus`, [ADR-0024](0024-agent-status-interface.md)), the PIN rules and the effective policy (`GetPinRules`, `GetEffectivePolicy`, [ADR-0014](0014-agent-bus.md)), the person's own rules (`GetUserPolicy`, `SetUserPolicy`), and setting and changing the PIN (`SetPin`, `ChangePin`). Four things have no call:

1. **Whether a PIN is set, and when it was last changed.** A new person is led through setting a PIN first; someone with a PIN sees "PIN set on 3 November".
2. **Fingers:** which are enrolled, adding one (which takes several touches of the sensor), and removing one.
3. **The face:** whether one is recorded, recording it, testing it, and deleting it.
4. **The reset** after a forgotten PIN, which [ADR-0003](0003-destructive-reset.md) defines: it deletes the person's root key in the TPM and every passkey bound to it, so that a new PIN can be set. The TPM, the Trusted Platform Module, is the chip that keeps the keys so that no program can copy them.

Two questions cut across all four.

**Who may add a way in.** A finger or a face, once enrolled, signs the person in. Someone who finds the session unlocked for a minute could enrol their own finger and later open the lock screen with it. Windows Hello asks for the PIN before it adds a finger, for this reason. fprintd's own rule lets anyone in the active session enrol for themselves without a check.

**How long-running work reports.** Enrolling a finger takes several touches over many seconds, and the page shows each one ("Lift your finger and touch again, 3 of 8"). Setting a PIN already works as a *prompt*, the Agent's word for one attempt: the page opens a prompt, calls `SetPin(prompt_id)`, which returns at once, and the Agent reports the outcome with the `Result` signal to the connection that subscribed. The same shape fits enrolment, with one more signal for each step.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. Prompt-based calls, one per action; enrolment asks for the PIN on the PIN socket first; the reset is authorised by polkit with the account password** | Reuses the prompt, `Result` and the PIN socket the page already uses for `ChangePin`; a finger or a face can only be added by someone who knows the PIN; the reset follows ADR-0003, which names the account password | A new signal, `EnrolProgress`; the Agent becomes a client of polkit |
| B. One call that returns everything (`GetEnrolment`) and one that does everything (`Enrol(kind, …)`) | Fewer members | One call depends on fprintd, Howdy and the TPM at once, and fails as a whole when one is missing; a generic call has arguments that mean different things per kind |
| C. Enrolment without the PIN, as fprintd allows | Simpler; one step fewer for the person | Anyone at an unlocked session adds a way in |

## Decision

**Option A.** In plain words: every action of the page is one Agent call on a prompt, as setting the PIN already is; adding a finger or a face needs the PIN first, and the reset needs the account password through polkit.

All names below are on `io.github.LinuxHello.Agent1`. Every call answers only for the caller's own user, read from the bus credentials as for every other call (the uid, [ADR-0014](0014-agent-bus.md), amendment of 2026-11-16), except where root is named. Errors come from the closed set of ADR-0014 (amendment of 2026-11-17): `Denied`, `LimitReached`, `InvalidArgument`, `InvalidPolicy`, `Unavailable`, `Damaged`. Each call is named in the list of `GetCapabilities` once it is built, so the page can hide a section the Agent cannot serve.

### 1. The PIN's state

`GetPinState() -> (b is_set, t changed_at)`. `is_set` says whether the caller has a PIN record. `changed_at` is when the PIN was set or last changed, in seconds since 1 January 1970 (UTC), the value the Agent already keeps for the PIN's expiry ([ADR-0021](0021-pin-transport.md), amendment of 2026-11-21); it is `0` when no PIN is set. A record the Agent cannot read is `Damaged`. Nobody learns anything about another user's PIN: there is no argument, and root asking gets root's own answer.

Test names: `pin_state_says_whether_the_callers_pin_is_set`, `pin_state_is_only_the_callers_own`.

### 2. Fingers

The finger names are fprintd's closed set of ten: `left-thumb`, `left-index-finger`, `left-middle-finger`, `left-ring-finger`, `left-little-finger`, and the same five for `right-`. Any other name is `InvalidArgument`.

- `ListFingerprints() -> as`: the caller's enrolled fingers, in the order above. `Unavailable` when fprintd or a reader is not there.
- `EnrolFingerprint(s prompt_id, s finger)`: on a prompt the caller opened for itself, the Agent first waits for the caller's PIN on the PIN socket (the caller sends `ExpectPin(prompt_id)` and the PIN, as for `ChangePin`) and checks it through the TPM, counting a wrong PIN like any other. Only then does it claim the reader for the caller and start fprintd's enrolment. It returns at once. Each step of the enrolment is an `EnrolProgress` signal (point 4) and the end is the `Result` signal: `success`, or `failure` with a reason. A finger that is already enrolled is enrolled again (fprintd replaces it).
- `DeleteFingerprint(s finger)`: deletes one of the caller's fingers and returns when it is done. It needs no PIN: removing a way in cannot let anyone in, and fprintd already lets the person do it. Deleting a finger that is not enrolled succeeds and changes nothing.

The Agent reaches fprintd as it does for checking a finger ([ADR-0023](0023-pam-module-and-login-failure.md), amendment of 2026-11-19): it claims the default device for the user's name, calls `EnrollStart(finger)`, reads the `EnrollStatus` signal and always calls `EnrollStop` and `Release`. The polkit rule that Linux Hello ships for the Agent's own user (polkit is the service that decides whether a program may do a privileged action) is widened by the action `net.reactivated.fprint.device.enroll`, which fprintd checks for enrolling and deleting. fprintd's D-Bus interface was read from its documentation, not yet from the version on Ubuntu 26.04; the implementation checks it there.

Test names: `enrolment_asks_for_the_pin_first`, `a_wrong_pin_starts_no_enrolment_and_counts`, `enrolment_reports_each_touch`, `a_caller_enrols_and_deletes_only_its_own_fingers`, `an_unknown_finger_name_is_invalid`.

### 3. The face

The face calls stand on the privileged helper of [ADR-0015](0015-face-capture-and-enrolment.md), which runs Howdy's commands as root on the Agent's behalf ([#272](https://github.com/LinuxHello/linux-hello/issues/272), built). There is no live camera picture; the page shows guided text and the result of a test, as ADR-0015 decided.

- `HasFace() -> b`: whether the caller has at least one face model. `Unavailable` without the helper or without Howdy.
- `EnrolFace(s prompt_id)`: PIN first on the PIN socket, exactly as for `EnrolFingerprint`; then the helper records a face model for the caller. Steps are `EnrolProgress` signals and the end is `Result`. A new model is added next to those that exist, as `howdy add` does.
- `TestFace(s prompt_id)`: one recognition attempt for the caller, ending in `Result` (`success`, or `failure` with `no-face`, `too-dark` or `not-recognised`). It needs no PIN: it lets nobody in, because it is not a sign-in and answers only the person at the page.
- `DeleteFace()`: deletes every face model of the caller. No PIN, for the reason given for fingers.

Test names: `face_enrolment_asks_for_the_pin_first`, `a_face_test_signs_nobody_in`, `a_caller_deletes_only_its_own_face`.

### 4. The progress signal

`EnrolProgress(s prompt_id, s step, u done, u needed)`, sent only to the connections that subscribed to the prompt (unicast, as every signal of the Agent). `done` and `needed` count the touches or pictures; `needed` is `0` when the method does not say. `step` is a closed set; a new step is an additive change:

| `step` | Meaning | Comes from |
| :-- | :-- | :-- |
| `waiting` | Touch the sensor, or look at the camera | before the first touch, and after each passed one |
| `passed` | One touch or picture was taken | fprintd `enroll-stage-passed`; the helper |
| `retry` | Touch again, the same way | fprintd `enroll-retry-scan` |
| `too-short` | The swipe was too short | fprintd `enroll-swipe-too-short` |
| `not-centred` | Put the finger in the middle of the sensor | fprintd `enroll-finger-not-centered` |
| `lift` | Lift the finger and touch again | fprintd `enroll-remove-and-retry` |
| `too-dark` | The camera sees too little | the helper |
| `no-face` | The camera sees no face | the helper |

The end of the enrolment is never a progress step; it is the `Result` signal. Its reason gains three words, an additive change to the closed set of ADR-0014: `duplicate` (fprintd `enroll-duplicate`, the finger is already enrolled for another user or another finger), `storage-full` (fprintd `enroll-data-full`) and `device-gone` (fprintd `enroll-disconnected`). Any other failure of fprintd or the helper is `failure` with no reason.

Test name: `progress_steps_are_a_closed_set`.

### 5. The reset after a forgotten PIN

`Reset(s prompt_id)`: on a prompt for the caller's own user, the Agent asks polkit whether the caller may do the action `io.github.LinuxHello.reset`, with the caller's bus connection as the subject (polkit's `system-bus-name` subject, which a process cannot fake by reusing a process id) and with interaction allowed. polkit's agent in the person's session, which KDE ships, then asks for the account password, and the default of the action is `auth_self`: the person proves who they are with the account password, as ADR-0003 says. The call returns at once; the end is the `Result` signal. Root may call it on a prompt it opened for any user, with no polkit check, so that `sudo linuxhello-ctl reset --user anna` works for an administrator.

When it is authorised, the Agent, in this order:

1. deletes every device-bound passkey of the user in the TPM provider;
2. deletes the PIN record and the wrapped root key;
3. clears the user's count of wrong PINs and their lockout.

It keeps the user's own policy layer, the enrolled fingers (they are fprintd's, and they can sign in again only once a new PIN exists, because the PIN is the root, invariant 1) and the face models. It does not set a new PIN; the page calls `SetPin` next. A reset that stops half way is reported as `failure`, and a second reset finishes it; each step deletes only what is still there.

The page shows what will be lost before it calls `Reset`, from the warning list of [#157](https://github.com/LinuxHello/linux-hello/issues/157). How many passkeys that is, the Agent does not say in this decision; a count call is left to #157.

Test names: `reset_needs_polkit_or_root`, `reset_deletes_what_adr_0003_says_and_nothing_else`, `reset_keeps_fingers_face_and_policy`, `a_half_done_reset_is_finished_by_the_next`.

### 6. What this decision does not change

`SetUserPolicy` still needs no proof of who the caller is; that is [#131](https://github.com/LinuxHello/linux-hello/issues/131), which may later require the PIN as `EnrolFingerprint` does. The amendment of 2026-12-06 to [ADR-0018](0018-user-policy-layer.md) decides exactly that. The PIN dialog keeps `SetPin`, `ChangePin`, `ExpectPin` and `GetPinRules` as they are.

## Consequences

**Easier:**

- The settings page does everything over one bus connection and the PIN socket, with no program started and nothing parsed from text.
- A finger or a face can be added only by someone who knows the PIN, so an unlocked session left alone for a minute does not give a stranger a way in.
- The reset uses the account password through polkit, the dialog every KDE user already knows, and the Agent never sees that password.
- Each section of the page can be hidden by `GetCapabilities` when its service (fprintd, the Howdy helper) is missing.

**Harder:**

- Eight new members and one signal to confine and test; the Agent's AppArmor profile and bus policy need polkit's `CheckAuthorization` and fprintd's enrolment calls.
- The Agent becomes a client of polkit, and Linux Hello ships a polkit action file for `io.github.LinuxHello.reset`.
- The face calls wait for the Howdy helper (#272).
- `linuxhello-ctl` needs the same reset for an administrator, as root, and a person at a text console has no polkit agent, so they cannot reset their own enrolment without an administrator.

## Amendment 2026-12-22 (accepted): the page can name the websites whose passkeys a reset destroys

Decided by the maintainer on [linux-hello#634](https://github.com/LinuxHello/linux-hello/issues/634) (option A). Point 5 left open what the page may learn about the passkeys that a reset deletes. This settles it.

`ListPasskeyWebsites() -> as`: the websites (relying-party ids, such as `example.com`) for which the caller has a passkey in the TPM that the Agent's list, the Credential Index, records. Each name appears once, in alphabetical order. An empty list means that nothing is recorded.

- It has no argument and answers only for the caller's own user, as every call here does. Root gets root's own answer.
- It asks for no PIN: after a loss, such as a cleared TPM, the PIN no longer works, and that is when the person needs the list.
- A list the Agent cannot trust is the error `Damaged`, never an empty answer.
- It returns names only: no account name, date or credential ID.
- The page must also say that some passkeys may not be listed. A website that does not ask for its passkey to be remembered leaves no record on the computer.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. Website names only** (chosen) | The person knows where to register again | Any program of the same user can read which websites have a passkey here |
| B. Website, account name and date | Tells two accounts at one website apart | The same programs also learn the account names |
| C. No call, a general warning | Nothing new is readable | The person must remember the websites |

Test names: `the_passkey_websites_are_only_the_callers_own`, `a_passkey_list_that_cannot_be_trusted_is_damaged_never_empty`, `each_passkey_website_is_named_once_without_the_account`.

**Easier:** the reset dialog can say what is lost, and a second call can add details later without changing this one.

**Harder:** one more member that cannot be taken back, and the Agent now tells a program of the same user something it kept to itself.

## Amendment 2026-12-26 (accepted): after the PIN the page lists each passkey and can delete one

Decided by the maintainer on [linux-hello#763](https://github.com/LinuxHello/linux-hello/issues/763) (option A), for [linux-hello#762](https://github.com/LinuxHello/linux-hello/issues/762).

A person can have several passkeys on one computer, and two of them can be for the same website, for example a private and a work account. Today the page can name the websites and nothing more, and the only way to remove a passkey is the reset, which removes all of them. The amendment of 2026-12-22 kept the account names from the page on purpose: a call without a PIN can be made by any program of the same user, and that program would learn the names too. This amendment keeps that rule and puts the PIN in front of the names.

**In plain words:** the page shows the websites at once. The person types the PIN once, and for the next five minutes that page, and no other program, can show the accounts and delete a passkey.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. The PIN once, then the accounts and the deletion** (chosen) | Another program of the same user learns no account name and deletes nothing | One PIN entry before the list; three new names on the bus |
| B. The accounts without a PIN, the PIN for each deletion | The list is there at once | Any program of the user reads the account names, which the amendment of 2026-12-22 ruled out |
| C. Websites only, the PIN to delete everything for one website | One new name; no account name leaves the Agent | Two accounts at one website cannot be told apart, and both go together |

**Option A,** in these parts:

1. **`OpenPasskeyList(s prompt_id)`** on `io.github.LinuxHello.Agent1`: on a prompt that the caller opened for itself, the Agent waits for the caller's PIN on the PIN socket, as for `EnrolFingerprint`, and checks it through the TPM. A wrong PIN counts like any other, and a locked-out person is refused. The call returns at once and ends with the `Result` signal. A finger or a face is not enough, as for every change of how a person signs in.
2. **`GetPasskeys(s prompt_id) -> a(ussst)`**: after that `Result` was `success`, the caller's passkeys in the TPM that the [Credential Index](../arc42/12-glossary.md#credential-index) records. For each: its number in this list, the website, the account name, the display name (either name may be empty), and when it was made, in seconds since the Unix epoch. In the order of the websites, the newest first within one. No credential ID and no key.
3. **`DeletePasskey(s prompt_id, u passkey)`** deletes one of them by its number and returns when that is done. The numbers of the others stay. A number that is not in the list, or that was deleted already, is `InvalidArgument`. When the new list cannot be written, nothing is deleted and the answer is `Unavailable`.
4. **How long it stays open.** The list belongs to the connection that opened the prompt. It closes when that connection closes the prompt or leaves the bus, when the session is locked, and five minutes after the PIN, whatever the page does. After that both calls are `Denied`.
5. **What deleting does.** The Agent removes the passkey's record, which holds the only copy of the wrapped key that the Agent keeps. An older copy of that file, for example in a backup that root made, would still open on this TPM with the PIN: the TPM keeps no list of its own. The website is not told and still shows the passkey in the person's account.
6. **What the page shows.** Before the PIN, the websites from `ListPasskeyWebsites`, which stays as it is. After it, one line for each passkey. Before a deletion it asks once more, names the website and the account, says that it cannot be undone and that the passkey should also be removed at the website. Names come from websites: the page shows them as plain text, without control characters and without characters that change the writing direction, as [ADR-0020](0020-presence-and-verification.md) says for the prompt window.
7. **What it does not list, and says so.** Passkeys that a website did not ask to be remembered leave no record here. Portable passkeys are in a file of KeePassXC ([ADR-0035](0035-portable-passkeys-in-a-separate-database.md)); the person sees and deletes them there. The Agent's own list of those holds no website name, so it could not show them without opening the file.
8. **The audit log** records that a list was opened and that a passkey was deleted, with the prefix of the website's hash that passkey records have already, and no name.

**Considered and not chosen:** the *credential management* command of the security key standard (CTAP 2.1), with which a browser's own settings page lists and deletes passkeys. It needs the PIN protocol of security keys, in which the browser sends the PIN over the virtual key. Linux Hello takes the PIN only through its own window and socket.

Tests the code will name: `the_passkey_list_opens_only_after_the_pin`, `a_wrong_pin_opens_no_passkey_list_and_counts`, `the_passkey_list_is_only_for_the_connection_that_opened_it`, `the_passkey_list_closes_after_five_minutes_and_at_a_lock`, `deleting_one_passkey_leaves_the_others`, `a_deleted_passkey_no_longer_signs_in`, `a_passkey_list_that_cannot_be_written_deletes_nothing`, `the_audit_log_names_no_website_and_no_account`.

**Easier:** the person sees what the computer holds, can clean up after a test or an old account, and keeps the other passkeys.

**Harder:** three members that cannot be taken back; the settings page learns account names for as long as the list is open; deleting the only way into an account becomes possible with one PIN and two clicks.

## Amendment 2026-12-27 (accepted): deleting a finger or the face needs the PIN

The maintainer decided the goal on 2026-12-27, in the walk through the use cases ([linux-hello#787](https://github.com/LinuxHello/linux-hello/issues/787)). The maintainer accepted the shape of the calls below the same day ([linux-hello#794](https://github.com/LinuxHello/linux-hello/issues/794)).

Points 2 and 3 let `DeleteFingerprint` and `DeleteFace` work without a PIN, because removing a way in cannot let anyone in. That is still true, but it left out mischief: somebody who sits down at an unlocked computer can remove the owner's fingers and face. The settings page now asks for the PIN before it deletes. Another program of the same user can still call the Agent, the Linux Hello system service, directly. So the Agent has to ask too.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. The two calls take a prompt, and the Agent checks the PIN first** (chosen) | One rule for adding and for deleting; no way around it through the Agent | The form of two calls changes; a settings page of an older version can no longer delete |
| B. Two new calls beside the old ones, which then refuse | The old names keep their form | Two names that do nothing, for ever |
| C. Only the page asks | Nothing to change | Any program of the user deletes without the PIN |

**Option A,** in these parts:

1. **`DeleteFingerprint(s prompt_id, s finger)`** and **`DeleteFace(s prompt_id)`** replace the forms of points 2 and 3. On a prompt that the caller opened for itself, the Agent waits for the caller's PIN on the PIN socket and checks it, exactly as `EnrolFingerprint` does. A wrong PIN counts like any other, and nothing is deleted. The call returns at once and ends with the `Result` signal.
2. **Changing the form is possible now,** because nothing has been released: the settings page, the setup wizard and the Agent come from the same build of the packages. A page of an older version gets an error, and nothing is deleted.
3. **Somebody who forgot the PIN** uses the reset (point 5), which keeps fingers and the face, sets a new PIN and can then delete.
4. **What Linux Hello cannot prevent.** fprintd, the service that reads fingerprint sensors, lets a person in the active session delete their own fingers without any check, with the command `fprintd-delete` or on KDE's Users page. For fingers this amendment therefore closes Linux Hello's own way only. A face can be deleted only through Linux Hello or by an administrator.

Properties P-42 and P-51 in linux-hello's `docs/security/properties.md` said that deleting needs no PIN. They were changed with the code and now say that it does.

Tests the code will name: `deleting_a_finger_asks_for_the_pin_first`, `deleting_the_face_asks_for_the_pin_first`, `a_wrong_pin_deletes_nothing_and_counts`.

**Easier:** a prank at an unlocked computer cannot take a person's face away.

**Harder:** one more PIN entry for each deletion.

## Amendment 2026-12-27, second part (accepted): the account password ends a PIN lock early, once

After several wrong PINs the Agent locks the PIN for some minutes, longer each time. The account password, the finger and the face still work. Whoever wants the PIN back sooner has one way today, the reset, and that deletes their passkeys. A colleague's prank can therefore cost the owner a long wait or their passkeys ([linux-hello#792](https://github.com/LinuxHello/linux-hello/issues/792)).

**What there is to weigh.** The PIN opens the passkeys; the account password does not. If the account password could end every lock, somebody who knows it could try three PINs, end the lock and try three more, without limit. A program could do that by itself. The number of times must therefore be limited.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. The account password ends a lock early, once until the right PIN was entered** (chosen) | The owner is back at once after a prank; an attacker with the account password gains three guesses and no more | A second prank before the owner has used the PIN has to be waited out |
| B. As often as the person likes | Simplest to explain | Unlimited guesses at the PIN for whoever knows the account password |
| C. As today | Nothing to build | Wait, or lose the passkeys |

**Option A,** in these parts:

1. **`EndPinLock(s prompt_id)`** on `io.github.LinuxHello.Agent1`. On a prompt that the caller opened for its own user, the Agent asks polkit, the service that decides whether a program may do a privileged action, for the action `io.github.LinuxHello.end-pin-lock` with the default `auth_self`. KDE then asks for the account password, as it does for the reset; the Agent never sees it. The call returns at once and ends with the `Result` signal.
2. **What it does:** the same as if the time had run out. The person gets the tries that follow a lock. The number of locks so far is kept, so the next lock is as long as it would have been anyway.
3. **Once.** After it was used, it is refused with `LimitReached` until the right PIN has been entered. The Agent stores this with its count of wrong PINs, so a restart does not bring it back.
4. **When the PIN is not locked** the call is `InvalidArgument`, and the account password is not asked for.
5. **The TPM's own limit stays as it is.** The TPM, the chip that holds the keys, counts wrong PINs itself, and nothing here resets that count.
6. **Root** may call it for any user on a prompt it opened, as for the reset, and the limit of point 3 does not apply to root, who can change the Agent's files in any case.
7. **The audit log** records that a lock was ended early, and for which user.

Left out here: telling the owner at the next sign-in that somebody typed wrong PINs. It needs a design of its own.

Tests the code will name: `ending_a_pin_lock_needs_the_account_password`, `a_pin_lock_is_ended_early_only_once_until_the_right_pin`, `ending_a_lock_keeps_the_length_of_the_next_one`, `a_restart_does_not_give_the_early_end_back`.

**Easier:** a prank costs the owner one password entry.

**Harder:** one more call and one more polkit action that cannot be taken back once they are released; three more guesses for whoever knows the account password.

## Amendment 2026-12-28 (accepted): one PIN for a round of changes, and a test for each new finger

Decided by the maintainer on [linux-hello#827](https://github.com/LinuxHello/linux-hello/issues/827), after adding several fingers on a real computer.

Every recording and every deletion asks for the PIN, also when a person adds three fingers in a row. And nothing checks afterwards whether a new finger works: the person finds out at the next locked screen.

**In plain words:** the person types the PIN once. For as long as they are busy, they can add, delete and test fingers and the face without it. After each new finger the page asks for one more touch, to see that it works.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. The Agent keeps a round open after the PIN** (chosen) | One PIN for a round; the PIN is kept nowhere | Two names on the bus that stay; whoever sits down at the open page within a minute can add a finger |
| B. The settings page remembers the PIN | No new name | The PIN stays in the memory of System Settings, which is not protected as the passkey window is |
| C. The PIN for each change, as before | Nothing to build | Three fingers, three PINs |

**Option A,** in these parts:

1. **`OpenEnrolment(s prompt_id)`** on `io.github.LinuxHello.Agent1`: on a prompt that the caller opened for itself, the Agent, the Linux Hello system service, waits for the caller's PIN on the PIN socket and checks it, as for `EnrolFingerprint`. A wrong PIN counts like any other. The call returns at once and ends with the `Result` signal. After a `success` the round is open on this prompt.
2. **What the round allows.** `EnrolFingerprint`, `DeleteFingerprint`, `EnrolFace` and `DeleteFace` on this prompt then ask for no PIN. On any other prompt they ask, as before. The round allows nothing else: not a change of the PIN, of the policy or of the passkeys.
3. **How long it stays open.** One minute after the last change ended, and five minutes after the PIN in any case. A recording that runs is activity and is not cut off. It closes at once when the person presses **Done**, when the page closes the prompt or leaves the bus, and when the session is locked. The maintainer set the minute: five are a lot when the page just stands there.
4. **`TestFingerprint(s prompt_id)`** makes one attempt to recognise a finger of the caller, on a prompt the caller opened for itself, and ends with `Result`: `success`, or `failure` with `not-recognised`. It signs nobody in and needs no PIN, as `TestFace`.
5. **What the test cannot say.** fprintd, the service that reads the sensor, says only that one of the person's fingers matched, not which one. The page asks for a touch with the new finger and does not promise more.
6. **The setup wizard uses the round too,** and no longer keeps the PIN in its memory for the first finger or face.
7. **The audit log** records that a round was opened, for which user, and each change as before.

Tests the code will name: `a_round_opens_only_after_the_pin`, `in_an_open_round_no_change_asks_for_the_pin`, `a_round_closes_after_a_minute_without_a_change_and_after_five_in_any_case`, `a_round_closes_at_a_lock_and_with_its_prompt`, `a_round_allows_nothing_but_fingers_and_the_face`, `a_round_is_only_for_the_prompt_that_opened_it`, `a_finger_test_signs_nobody_in`.

**Easier:** adding several fingers is one PIN and some touches, and the person sees at once that each finger works.

**Harder:** for up to a minute after the last change, a stranger at the open page can add a finger or take one away; two more names that cannot be taken back.

## Amendment 2026-12-28, second part: the account password ends a paused PIN once

Status of this amendment: accepted 2026-12-28, by the maintainer's merge of [pull request 207](https://github.com/LinuxHello/linux-hello-architecture/pull/207), for [linux-hello#830](https://github.com/LinuxHello/linux-hello/issues/830). Built in [linux-hello pull request 847](https://github.com/LinuxHello/linux-hello/pull/847) and tested with a software TPM and a stand-in for the password window, not yet on a real desktop. How often the account password may end the pause was put as a question of its own ([linux-hello#834](https://github.com/LinuxHello/linux-hello/issues/834)); the merge took option A.

**In one sentence:** the owner whose PIN is paused, because too many wrong PINs were typed on the computer, gets it back at once with the account password, and then has three wrong tries.

**What the pause is.** The Trusted Platform Module (TPM, the chip that keeps the keys) counts wrong PINs for the whole computer and forgets one only after a time, on the tested computer after two hours. When it has counted half of the tries it allows, 16 of 32 there, the Agent, the Linux Hello system service, pauses every PIN ([ADR-0024](0024-agent-status-interface.md), amendment of 2026-12-28). The other half is a reserve. This amendment says who may use the reserve, and how much of it.

**What there is to weigh.** The reserve belongs to everybody on the computer. When it is used up, no PIN works for anybody until the chip forgets a try. So one person must not be able to use it all, by accident, as a prank or with a program. And whoever knows only the account password must not get many guesses at the PIN, because the PIN opens the passkeys and the account password does not.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. Once per person, until the count is below half again** (chosen) | One person uses at most three tries of the reserve, so 15 tries last for at least five people | After a second prank on the same day the owner waits, or signs in with a finger, the face or the account password |
| B. Once until the right PIN, as for a lock of one person | The owner can end the pause after every prank | A user who alternates between the right PIN and wrong ones uses up the whole reserve, and then the PIN is paused for everybody |
| C. Never: only time ends the pause | Nothing to build, and no guesses | The owner waits up to two hours after a prank |

**Option A,** in these parts:

1. **No new name.** `EndPinLock(s prompt_id)` of the amendment of 2026-12-27 ends a pause too, with the same polkit action and the same question for the account password. When the person's own lock and the pause hold at the same time, one password ends both.
2. **What it gives.** The caller, and nobody else, may have a PIN checked again. A right PIN costs nothing and can be used as often as needed. After three wrong PINs the pause holds again for this person. The person's own lock goes on counting beside it, and whichever comes first stops them.
3. **Once.** After that, `EndPinLock` for a pause is refused with `LimitReached` until the chip's count has fallen below half. The Agent stores the use and the wrong tries with its count of wrong PINs, so a restart does not bring them back.
4. **The chip is not touched.** Its count is not reset and its settings are not changed. The provider's stop one try before the limit holds for everybody, also after the account password.
5. **When nothing is locked or paused** the call is `InvalidArgument`, as before.
6. **Root** may end the pause for any user, and the limit of point 3 does not apply to root. The provider's stop does.
7. **The audit log** records that a pause was ended, and for which user.

Tests the code will name: `the_account_password_ends_a_paused_pin`, `a_pause_is_ended_only_once_until_the_count_is_below_half`, `three_wrong_pins_after_the_early_end_pause_the_pin_again`, `one_user_cannot_use_up_the_reserve`, `ending_a_pause_does_not_end_it_for_another_user`, `the_last_try_before_the_limit_is_kept_after_an_early_end`, `a_restart_does_not_give_the_early_end_of_a_pause_back`.

**After a restart** the pause weighs more, because no finger and no face is accepted until the PIN has been typed once ([ADR-0029](0029-biometric-unlock-tpm-policy.md), amendment of 2026-12-28). The owner signs in with the account password. To use a finger, the face or the passkeys again before the pause is over, they end it with the account password and type the PIN. When that one time is used up, they sign in with the account password until the count is below half.

**Easier:** after a prank the owner is back in seconds instead of hours, and nobody loses passkeys.

**Harder:** three more guesses at the PIN for whoever knows the account password; the Agent has to know the chip's count before each check of a PIN.

### Amendment 2026-12-29: the pages ask for the PIN in the passkey window

Accepted, 2026-12-29, on the maintainer's decision the same day (option A of [linux-hello#874](https://github.com/LinuxHello/linux-hello/issues/874)). Built in linux-hello pull requests [880](https://github.com/LinuxHello/linux-hello/pull/880) (the Agent and the window) and [881](https://github.com/LinuxHello/linux-hello/pull/881) (the pages and the setup). Where this ADR says that a page sends the PIN with `ExpectPin`, it calls `AskForPin` instead, and Linux Hello's own window asks. The calls that make the changes stay as they are. The page where the PIN is chosen or changed keeps its fields. Everything else is in [ADR-0034](0034-prompt-ui-program.md), *Amendment 2026-12-29*.

### Amendment 2026-12-29, second part: KDE's administrator window takes the PIN or a finger, except where the account password is meant

Accepted, 2026-12-29, on the maintainer's decision the same day (option A of [linux-hello#802](https://github.com/LinuxHello/linux-hello/issues/802)). Built for Ubuntu 26.04 in linux-hello pull requests [885](https://github.com/LinuxHello/linux-hello/pull/885), [886](https://github.com/LinuxHello/linux-hello/pull/886) and [887](https://github.com/LinuxHello/linux-hello/pull/887), and tried in a virtual machine, not yet with a real fingerprint reader. On Ubuntu 24.04 the window stays as it was.

**In one sentence:** the window "Authentication Required", which opens for an update or a system setting, takes the PIN or a finger, but the reset of a forgotten PIN and the early end of a PIN lock or pause still need the account password.

**Why.** The account password is meant to be the way around Linux Hello when something is wrong. This window is the last place on the desktop where people meet it in daily use.

**The problem.** The window belongs to KDE and works for *polkit*, the Linux service that decides who may do what. polkit asks through one list of PAM modules, `polkit-1`, for every question, and does not tell a module which question it is. In a trial on Ubuntu 26.04 a PIN was therefore also accepted for the action `io.github.LinuxHello.reset`. Whoever knows the PIN could then delete it and the passkeys with it.

1. **`pam_linuxhello` gets a line in `polkit-1`,** written and removed by `linuxhello-pam` like the others, with a value of its own for the option `context`: `admin-window`.
2. **The rules are those of `sudo`.** The policy gets no new context: a method that is off for `sudo` is off here, and the face stays off unless the administrator allows it.
3. **While the Agent itself waits for the account password of a person,** because it has asked polkit for a reset or for the early end of a lock or a pause, it offers this window no method for that person. The module then steps aside, and the window asks for the password. The Agent knows this without polkit's help: a window for its own question can only open after it has asked.
4. **A yes from polkit that the Agent did not ask for does nothing.** The Agent acts only on the answer to its own question. This is so today.
5. **Somebody must be at the computer.** On Ubuntu 26.04 polkit's helper runs outside the person's session. For this context the Agent therefore looks at the sessions of the person who is asked: one of them is at the computer, in front and not locked, and none is remote.
6. **The question is sent as a message too.** KDE's window drops the question of a PAM module and always shows "Password".

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. PIN and finger, except for the reset and the locks** (chosen) | The password is only the way around | One more rule in the Agent |
| B. PIN and finger for everything | The least to build | Whoever knows the PIN can delete it and the passkeys |
| C. The account password only | Nothing changes | People meet the password in daily use |

**What this does not protect.** An administrator who knows the PIN can run the reset with `sudo`, which takes the PIN. The rule matters for people who are not administrators. While the Agent waits, another question of polkit for the same person also wants the password; that is only a nuisance.

**Not tried:** Ubuntu 24.04, whose polkit is older and starts its helper in another way.

**Tests the code will name:** `the_admin_window_takes_the_pin`, `while_the_agent_waits_for_the_password_the_admin_window_gets_no_method`, `the_admin_window_follows_the_rules_of_sudo`, `a_remote_session_gets_no_method_in_the_admin_window`.

### Amendment 2026-12-29, third part: the administrator window is only for the person who sees it

Accepted by the maintainer on 2026-12-29, when they asked for the fixes of the security review's update of that day ([the review](https://linuxhello.github.io/security-review.html), finding R-33). It replaces point 5 of the second part.

**In one sentence:** the PIN or a finger answers KDE's window "Authentication Required" only when the program that shows the window runs as the same person and is at this computer.

**The problem.** *polkit*, the Linux service that decides who may do what, lets anybody name an administrator who is to approve an action. Its helper then runs the PAM modules for that administrator, as root. The Agent looked only at where the administrator is. So another user, also one who had come in over SSH, could start the fingerprint reader of an administrator who sat at the computer, and a touch would have approved what the other user wanted.

1. **Who shows the window.** On Ubuntu 26.04 the program that shows it, KDE's own or one in a terminal, talks to polkit's helper over a socket that is the helper's standard input. The kernel says which process and which user are at the other end. The PAM module asks it, and steps aside unless that user is the one who is to approve. The window then takes the account password.
2. **What the Agent is told.** The module calls `Authenticate` with `admin-window:` and the number of that process. Only root may name a process; from anybody else the call is `Denied`. When root names none, the window gets no method.
3. **What the Agent checks.** As before, the person has a session at this computer that is in front and not locked, and none that is remote. The named process must also be at this computer, by the same rules as for `sudo` ([ADR-0023](0023-pam-module-and-login-failure.md)).
4. **What does not work any more:** approving with a finger what another user asked for on their screen. The account password still does it.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. Look at who shows the window** (chosen) | The window keeps the PIN and the finger for the person who sees it | Depends on how polkit starts its helper; where that is not known, only the password works |
| B. Only the account password in this window | Nothing to get wrong | Takes back what the second part gave |

**Tests:** `the_admin_window_is_only_for_the_person_who_sees_it`, `the_admin_window_looks_at_the_person_and_at_who_asks`, `the_admin_window_names_who_shows_it_in_one_way`.

### Amendment 2026-12-29, fourth part: a first PIN needs the account password

Status of this amendment: accepted with the maintainer's merge of the pull request that adds it. The maintainer asked for it on 2026-12-29, with the fixes of the security review's update of that day ([the review](https://linuxhello.github.io/security-review.html), finding R-34). It brings one new name, the polkit action `io.github.LinuxHello.set-first-pin`.

**In one sentence:** whoever sets a PIN for the first time, or after a reset, types their account password once, in the window of the desktop.

**The problem.** The PIN is what everything else asks for: a new finger, a change of the rules, `sudo`. `SetPin` asked for nothing. The packages turn Linux Hello on for `sudo` before anybody has a PIN, so a program that runs as a person without one could choose a PIN, answer `sudo` with it and be root. The person would have done nothing.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. The account password before a first PIN** (chosen) | Closes the gap at its root, also after a reset; the same window as for the reset | One more question in the setup; a first PIN cannot be set over SSH |
| B. Turn `sudo` on only once there is a PIN | No question more | The program sets the PIN first and waits; the administrator's choice at the installation means less |
| C. Nothing | Nothing to do | Any program of such a person becomes root |

1. **When.** `SetPin` takes the PIN as before and checks it against the rules. Then the Agent asks polkit, the service that decides whether a program may do a privileged action, for `io.github.LinuxHello.set-first-pin`, with `auth_self` and only in the session in front, as for the reset. It stores the PIN only after a yes.
2. **`ChangePin` stays as it is:** it needs the current PIN.
3. **The administrator window** gets no method for that person while polkit asks, as for the reset (second part, point 3).
4. **Root** sets its own PIN without the question.
5. **After "I forgot my PIN"** the password is typed twice, for the reset and for the new PIN. Letting the first answer count for both would let any program of the person set the PIN in between.
6. **How it ends:** `cancelled` when the person closes the window; `failure` with `not-recognised` for a wrong password, and where nobody can be asked, as over SSH; `failure` without a reason when polkit is missing.

**What this does not protect.** A program of the person can draw a window that looks like the one that asks for the password.

**Tests:** `a_first_pin_needs_the_account_password`, `a_first_pin_is_not_set_without_the_account_password`, `every_polkit_action_asks_for_the_persons_own_password_in_front_only`.
