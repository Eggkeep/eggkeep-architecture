---
type: adr
subject: pam_linuxhello is a thin synchronous client, and login falls through to the account password when Linux Hello fails
artifact: adr
status: accepted
owner: "@atterdag"
concepts: [pam, pam-linuxhello, method-orchestrator, fail-closed, availability, account-password]
tags: [adr, pam, security]
sources: ["0014-agent-bus.md", "0016-prompt-hosts.md", "../spikes/0007-pam-dbus-method-state.md", "../spikes/0510-howdy-as-its-own-user.md", "https://github.com/LinuxHello/linux-hello/issues/147"]
date: 2026-11-15
---

# ADR-0023: A thin PAM module, and what login does when Linux Hello fails

## Status

Accepted, 2026-11-15, on the maintainer's decision the same day (proposed 2026-11-15). Amends the `Method Orchestrator` component in [workspace.dsl](../workspace.dsl), which sits inside `pam_linuxhello`. Answers [issue 147](https://github.com/LinuxHello/linux-hello/issues/147); builds on [ADR-0014](0014-agent-bus.md) and [spike 0007](../spikes/0007-pam-dbus-method-state.md). Amendment accepted 2026-11-19, on the maintainer's decision the same day (proposed 2026-11-19): the method that hands the conversation to the Agent is `Authenticate(prompt_id, context)` (see *Amendment 2026-11-19*). The second part of the same amendment accepted 2026-11-19: how the fingerprint, face and PIN methods run and what more than one factor does (see *Amendment 2026-11-19, second part*). Amendment accepted 2026-11-21, on the maintainer's standing approval of the lead's recommendations (proposed 2026-11-21): how the module talks to the bus and asks for the PIN (see *Amendment 2026-11-21*). Amendment accepted 2026-12-04, on the maintainer's decision the same day (option (a) on [linux-hello#141](https://github.com/LinuxHello/linux-hello/issues/141)): the face helper asks the camera for its picture formats to enforce `face_requires_ir`, in a third module allowed `unsafe` code (see *Amendment 2026-12-04*). Amendment accepted 2026-12-08, on the maintainer's decision the same day (proposed 2026-12-07, after [spike 0510](../spikes/0510-howdy-as-its-own-user.md)): the face check runs as an account of its own, `linuxhello-face` (see *Amendment 2026-12-07*). Amendment accepted 2026-12-24, on the maintainer's approval of the Lead's recommendations for that day: the module asks the Agent also for a program that the user's service manager started (see *Amendment 2026-12-24*). The second part of the same amendment accepted 2026-12-24, on the maintainer's decision the same day (option A on [linux-hello#750](https://github.com/LinuxHello/linux-hello/issues/750)): the Agent starts a sensor for such a program while no session of the user is remote (see *Amendment 2026-12-24, second part*). Amendment accepted 2026-12-26, on the maintainer's decision the same day (option A on [linux-hello#756](https://github.com/LinuxHello/linux-hello/issues/756)): what the module does after an empty Enter and after a wrong PIN (see *Amendment 2026-12-26*). The second part of the same amendment accepted 2026-12-26, on the maintainer's decision the same day (option A on [linux-hello#759](https://github.com/LinuxHello/linux-hello/issues/759)): what the module does with an answer that comes after the attempt has ended (see *Amendment 2026-12-26, second part*). The third part accepted 2026-12-26, on the maintainer's decision the same day (option A on [linux-hello#766](https://github.com/LinuxHello/linux-hello/issues/766)): at the login screen SDDM the account password is tried before Linux Hello (see *Amendment 2026-12-26, third part*). Amendment accepted 2026-12-27, on the maintainer's decision the same day (option A on [linux-hello#794](https://github.com/LinuxHello/linux-hello/issues/794)), for [linux-hello#788](https://github.com/LinuxHello/linux-hello/issues/788): at the login screen the camera waits for a PIN that is already typed (see *Amendment 2026-12-27*). Second amendment of that day accepted 2026-12-27, on the maintainer's decision the same day (option C on [linux-hello#805](https://github.com/LinuxHello/linux-hello/issues/805)): the word `password` asks for the account password, and so does a locked PIN (see *Amendment 2026-12-27, second part*). Amendment accepted 2026-12-28, on the maintainer's decision the same day (option A on [linux-hello#855](https://github.com/LinuxHello/linux-hello/issues/855)): a finger or the face opens the lock screen without Enter (see *Amendment 2026-12-28*). Amendment accepted 2026-12-31, on the maintainer's decision the same day (option A on [linux-hello#932](https://github.com/LinuxHello/linux-hello/issues/932); proposed 2026-12-30): the lock screen gets a sensor only for a locked session at this machine (see *Amendment 2026-12-30*).

## Context

The model has `pam_linuxhello` run face, fingerprint and PIN in parallel itself, with an async runtime, inside `sudo` (setuid), the greeter helper (root) and the lock screen (a worker thread of the user's process). Threads, an executor, D-Bus connections and child processes inside someone else's process are where crashes, `fork` and signal hazards, leaked descriptors and environment problems come from, and the module is the one place allowed to use `unsafe`. Spike 0007 left the async runtime, connection time and `sudo`'s environment untested.

"Fail closed" is defined for policy and confinement, not for login. If the Agent is down, the profile is in complain mode, the TPM is locked or a context is unsatisfiable, nothing says whether the user still gets a password prompt. A security component that locks people out of their machine gets removed.

| Question | Option | Pros | Cons |
| :-- | :-- | :-- | :-- |
| Where do the methods run | **A. The Agent; the module is a thin synchronous client** | No threads, executor or children in a host process; the Agent already holds the prompt state | The Agent becomes a dependency of every login, so availability matters (issue 145) |
| | B. A per-request helper process | Isolates the work | One more process to start, supervise and confine |
| | C. Inside the module, async, as drawn today | Fewest parts | The hazards above, in the process of someone else |
| What login does on failure | **A. `PAM_AUTHINFO_UNAVAIL`, and the shipped PAM snippets keep `pam_unix` after it** | The user can still log in, unlock and `sudo`; the password never opens TPM keys | With Linux Hello down, a context that policy sets to two factors is satisfied by the password alone |
| | B. Linux Hello required, no fall-through | Policy is held strictly | A down Agent, a locked TPM or an unsatisfiable context locks everyone out |

## Decision

**Option A for both questions.**

1. **`pam_linuxhello` is a small synchronous client.** It opens the prompt, hands the conversation to the orchestrator in the Agent over the system bus, waits with a hard deadline and maps the answer to a PAM code. It starts no thread, no async executor and no subprocess in the host process. The `Method Orchestrator` moves from the PAM module to the Agent in `workspace.dsl`; fingerprint and Howdy are run by the Agent, not by the module.
2. **Failure contract.** When Linux Hello is unavailable (the Agent is unreachable or hangs, its profile is not enforcing, the TPM is locked, a context is unsatisfiable) the module returns `PAM_AUTHINFO_UNAVAIL`. It never returns `PAM_SUCCESS` for that case (P-20). The shipped PAM snippets keep `pam_unix` after `pam_linuxhello`, so the account password still works for login, unlock and `sudo`. The account password never unlocks TPM keys (P-17): a login by password leaves passkeys and keys locked.
3. **Deadlines.** The connection to the Agent has a limit of 250 ms. The whole conversation is bounded by policy. When either is reached the module returns `PAM_AUTHINFO_UNAVAIL`, not an error that stops the stack.
4. **Names the tests will use** (properties in `docs/security/properties.md`, written in the code issues after this ADR): `pam_returns_within_its_deadline_when_the_agent_hangs`, `login_falls_through_to_the_account_password_when_linux_hello_is_unavailable`. P-20 keeps its test, `pam_never_succeeds_when_agent_is_unreachable`.

### Amendment 2026-11-19 (accepted): the method that starts an authentication is `Authenticate(prompt_id, context)`

Decision 1 says the module "hands the conversation to the orchestrator in the Agent over the system bus" and does not name the call. A method name and signature shipped to clients cannot be taken back (AGENTS.md, invariant 7), so this amendment names it.

In plain words: the PAM module first opens a prompt, as it does today. When it is ready it calls `Authenticate` once. From then on the Agent runs the methods (face, fingerprint, PIN) side by side, and the module learns what happens the way every client does: from the `ActiveMethods`, `State` and `Result` signals and from `GetState`. The call itself returns at once; it does not wait for the user.

1. **The method.** `Authenticate(s prompt_id, s context)` on `io.github.LinuxHello.Agent1`. It returns nothing. Success means the Agent has started the authentication for the prompt; the outcome arrives as the `Result` signal and in `GetState` (ADR-0014, amendment 2026-11-17, point 4).
2. **Who may call it.** Only the process that opened the prompt, the same rule as `ReportState`, `ClosePrompt` and `ExpectPin` ([ADR-0021](0021-pin-transport.md)). The user being authenticated is the prompt's subject; the caller names no user.
3. **The context.** One of `login`, `unlock`, `sudo` and `session`, the four contexts of the policy schema. The Agent asks the policy of the prompt's subject which methods that context allows and how many must succeed. Any other text is `InvalidArgument`.
4. **One at a time.** A second call for a prompt whose authentication is still running is refused with `LimitReached`. After `Result` the prompt can be authenticated again.
5. **Errors**, from the closed set of ADR-0014: `Denied` for a prompt that is not the caller's, one that does not exist and one with no subject (one fixed text for all, so nothing is told about other users' prompts); `InvalidArgument` for a malformed id or an unknown context; `LimitReached` as above; `Unavailable` when the Agent has no orchestrator running.
6. **Version.** `Authenticate` is a new optional member, an additive change under the rule of the ADR-0014 amendment of 2026-11-17: it is listed by `GetCapabilities`.
7. **The deadline.** The module's wait is bounded by policy as in decision 3; when it gives up it calls `ClosePrompt`, which cancels the methods that are still running.
8. **Tests the code will name:** `authenticate_starts_the_methods_of_the_context`, `authenticate_for_another_users_prompt_is_denied`, `a_second_authenticate_is_refused_while_one_runs`, `authenticate_is_listed_in_capabilities`.

Not decided here: how Howdy is run, how a PIN is checked, and what `factors` above 1 does; they are open on [linux-hello#195](https://github.com/LinuxHello/linux-hello/issues/195).

### Amendment 2026-11-19, second part (accepted): how the methods run

[linux-hello#195](https://github.com/LinuxHello/linux-hello/issues/195) left four questions open about what the Agent's orchestrator runs. The maintainer accepted the recommended answers on 2026-11-19.

In plain words: the orchestrator runs three kinds of method. Each is a small program part with two jobs, "try to recognise this user" and "stop now". This section says how each of the three does that job and what happens when a policy asks for more than one.

1. **Fingerprint** (decision D5). The Agent is a client of `fprintd`, the fingerprint service every Linux desktop already has (bus name `net.reactivated.Fprint`). It takes the default device, claims it for the user being authenticated, starts a verification, and reads the service's `VerifyStatus` signal. A match is success; `verify-no-match` is a failure with the reason `not-recognised`; the retry results (`verify-retry-scan`, `verify-swipe-too-short`, `verify-finger-not-centered`, `verify-remove-and-retry`) keep the scan going; `verify-disconnected` and `verify-unknown-error` mean the method is unavailable. To cancel, the Agent stops the verification and releases the device. The service must let the Agent's own user claim a device for someone else: a polkit rule for the `linuxhello` user ships with the Agent and allows exactly that and nothing wider.
2. **Face** (decision D2). Howdy has no bus interface, so the Agent starts it as a **child process** with a fixed command line (the compare script that Howdy's own PAM module runs, for the user being authenticated) and reads its exit code: 0 is success, 10 means the user has no face model (the method is unavailable), 11 means no match before its own timeout (a failure, `not-recognised`), 12 means it was aborted, anything else is unavailable. The child was meant to run under its **own AppArmor profile**, a child of the Agent's, that allows the camera device and Howdy's own files and nothing else. **Found while building it (2026-11-19):** the Agent's unit sets `NoNewPrivileges`, and then the kernel refuses to enter a profile of its own ("no new privs"), so the first implementation lets the child **inherit the Agent's profile**, which lists Howdy's files and the camera and denies the network, home directories, tracing and capabilities. That is weaker than intended (Howdy can reach what the Agent can reach, including the bus socket and the TPM device); a helper unit with its own profile is the way back, and is open on [linux-hello#195](https://github.com/LinuxHello/linux-hello/issues/195). To cancel, the Agent ends the child. Howdy's exit codes are those of the wrapper at the time of writing; the first implementation checks them against the installed version and the tests pin them.
3. **PIN** (decision D4). The Agent never compares a PIN itself. It asks the PIN lock whether the user may try ([#180](https://github.com/LinuxHello/linux-hello/issues/180)), then hands the PIN, which arrived on the PIN socket ([ADR-0021](0021-pin-transport.md)), to the verifier that stretches it and checks it against the TPM. Until the verifier exists the PIN method reports itself unavailable.
4. **More than one factor** (decision D3). When a policy asks for two factors, the orchestrator runs the methods one after the other, each of a different kind, and all of them must succeed; the first success of the first kind does not end the attempt. With one factor (the default of every context) methods still run side by side and the first success wins.

Not decided here: the exact polkit rule text and the AppArmor profile of the child; both are written in the code issues and tested on a real machine.

### Amendment 2026-11-21 (accepted): how the module talks to the bus and asks for the PIN

Decision 1 says the module is a small synchronous client with no thread, executor or child process. It did not say how a program can use D-Bus under those rules, nor how the module asks for a PIN while the Agent also waits for a finger or a face. Both shape what a person sees at every `sudo` and login, so this amendment fixes them.

In plain words: the module opens the system bus socket itself and speaks the D-Bus protocol on it one message at a time, so nothing runs in the background inside `sudo`. It starts the authentication, asks for the PIN at once, and tells the person that a finger or a face works too. Someone who uses the sensor or the camera presses Enter on an empty PIN, and the module then waits for that method's answer.

1. **The bus client.** The module connects to the system bus socket at its fixed path, `/run/dbus/system_bus_socket`, and never at an address from the environment: `sudo` runs the module with the invoking user's environment, so a user could otherwise point it at a bus of their own that answers "success". It authenticates with `EXTERNAL` (the bus reads the caller's uid from the socket), sends `Hello`, asks the bus which connection owns the Agent's name (`GetNameOwner`) and accepts signals only from that connection, and then writes method calls and reads messages in the calling thread, with a read timeout on the socket. It encodes and decodes the few message shapes it needs (strings, a 64-bit integer, a string array, a 32-bit integer) with a small codec of its own, in safe code with its own tests and a fuzz target. It does not use `zbus`: a `zbus` connection starts an executor thread, and its decoder of raw bytes is `unsafe`. The Agent's signals are unicast to the subscribed connection (ADR-0014), so the module adds no match rule. The PIN socket is also used only at its fixed path.
2. **The flow.** `OpenPrompt(id, uid)` with an id derived from the PAM service, the terminal or display and the process id; `Subscribe(id)`; `Authenticate(id, context)`. The module then reads `ActiveMethods` and, when it lists `pin`, asks for the PIN through the PAM conversation (no echo). A non-empty answer is announced with `ExpectPin(id)` and sent on the PIN socket ([ADR-0021](0021-pin-transport.md)). It then waits for `Result`, and always ends with `ClosePrompt(id)`.
3. **The question asked.** "PIN:" when only the PIN can be used. "PIN (or touch the fingerprint sensor and press Enter):" when the fingerprint method runs too, with "look at the camera" for a face. An empty answer sends no PIN and waits for the other methods. *Why:* a PAM conversation is one blocking question and the module may not start a thread, so it cannot listen for a finger while the person types. Asking for the PIN at once keeps PIN users fast; the extra Enter is the price for sensor users in this version. A greeter or lock screen that runs its own fingerprint service ([spike 0007](../spikes/0007-pam-dbus-method-state.md)) does not need it.
4. **The context.** A module argument names it: `context=login`, `context=unlock`, `context=sudo` or `context=session`, written in the shipped snippets. Without the argument, or with any other value, the module returns `PAM_AUTHINFO_UNAVAIL`. *Why:* guessing the context from the service name would make a new service silently take another context's rules.
5. **The answers.** `Result` `success` is `PAM_SUCCESS`. `failure` and `locked-out` are `PAM_AUTH_ERR`, with the reason shown as a conversation message (for `locked-out`, the minutes left). `cancelled` and a missing answer within the deadline are `PAM_AUTHINFO_UNAVAIL`. Every bus or socket error is `PAM_AUTHINFO_UNAVAIL` (decision 2). An unknown user is `PAM_USER_UNKNOWN`.
6. **Deadlines.** 250 ms to connect and finish `Hello` (decision 3). Each method call 2 seconds. The wait for `Result` after the PIN was sent, or after an empty answer, 30 seconds; the whole module never takes longer than 120 seconds, whatever the person does. A policy key for these limits is not added now.
7. **Unsafe code.** The PAM entry points and the conversation call are the crate's one audited `unsafe` module, listed in `scripts/ci/unsafe-allowlist.txt`. The bus client and the flow are safe code, tested without PAM.
8. **Tests the code will name:** `pam_returns_within_its_deadline_when_the_agent_hangs`, `pam_never_succeeds_when_agent_is_unreachable` (P-20), `an_empty_answer_sends_no_pin_and_waits_for_the_result`, `a_missing_or_unknown_context_is_unavailable`, `every_result_maps_to_its_pam_code`, `the_prompt_is_always_closed`.

Not decided here: a grace window that waits for a finger before asking for the PIN, and policy keys for the deadlines; both can be added after the prototype has been tried.

### Amendment 2026-11-23 (accepted): the Agent checks the caller's logind session before it starts a sensor

Today only the PAM module decides whether a `sudo` or a session unlock happens at this machine. It reads two facts, `PAM_RHOST` (the name of the remote host, which sshd sets) and the session file of [logind](../arc42/12-glossary.md#logind) (the systemd service that keeps one record per login session, with its seat and whether it is remote), and when the answer is "not here" it never asks the Agent. That check runs inside the program that asks, so it protects only against programs that choose to run it. This amendment answers finding R-04 of the [security review of 22 November 2026](https://linuxhello.github.io/security-review.html) and asks the Agent to make the same check for itself.

In plain words: someone who holds the user's stolen SSH key can get a shell as that user and talk to the Agent over the system bus like any local program. If the Agent starts the camera or the fingerprint reader for such a caller, the person sitting at the machine is matched without doing anything, and the caller is told "success". For the `sudo` context that is what the module already refuses; for the `session` context ("reverify before a passkey is used") the caller is not `sudo` at all but any program that wants to use the unlocked session, so the module's check does not stand in its way. The Agent therefore asks logind, with a question the caller cannot answer for itself, whether the caller sits in a [seat](../arc42/12-glossary.md#seat) at this machine, and starts a sensor only when it does. The PIN is never refused for this reason: someone who knows the PIN may type it from anywhere, and the PIN is what the TPM checks.

1. **What is checked.** When `Authenticate` starts a prompt of the context `sudo` or `session`, the Agent takes the process id of the connection that opened the prompt from the bus (`GetConnectionCredentials`, which a program cannot forge) and asks logind for that process's session. The caller is local only if the session has a seat, is not marked remote, and is active (in front). The other contexts are not checked here (see "Not decided").
2. **What happens when the answer is no.** The Agent offers the PIN and nothing else: `MethodsAvailable` and `ActiveMethods` list `pin` only, whatever the policy allows, and the face and fingerprint methods never start. The refusal is one audit record with a fixed word for the reason (`remote`, `no-seat`, `inactive` or `unknown`), rate limited like the other records of [ADR-0014](0014-agent-bus.md).
3. **Fail closed.** If logind is not there, does not answer within 500 milliseconds, or answers with something the Agent does not understand, the answer is "no" with the reason `unknown`: the person can still use the PIN, and a missing logind never turns a sensor on ([fail closed](../arc42/12-glossary.md#fail-closed)).
4. **How the Agent asks.** Over the system bus, with the three read-only questions `GetSessionByPID` and the properties `Remote`, `Seat` and `Active` of the session it names. It does not read `/proc` or logind's files: the Agent's unit hides other users' processes (`ProtectProc=invisible`) and its profile does not allow those files. The bus policy and the AppArmor profile of the Agent gain permission to call exactly these methods of `org.freedesktop.login1`, and nothing else of it. The question is asked on the job's own thread, never inside a bus handler, so a slow logind cannot hold up other callers (finding R-20), and it is asked once per prompt.
5. **No interface change.** The module still sends `PAM_RHOST` rules as before and passes nothing new. `OpenPrompt`, `Authenticate` and the signals keep their form, so this is not a one-way door.
6. **Tests the code will name:** `a_remote_session_gets_no_sensor_for_sudo`, `a_session_without_a_seat_gets_no_sensor`, `an_inactive_session_gets_no_sensor`, `a_logind_that_does_not_answer_gets_the_pin_only`, `a_local_active_session_gets_every_method_its_policy_allows`, `the_question_is_asked_about_the_process_the_bus_names`, `the_refusal_is_audited_with_a_fixed_word`. They run against a fake logind on a private bus.

Not decided here: whether `unlock` (the lock screen, which runs inside the user's own session) is checked the same way (decided since: *Amendment 2026-12-30*), and `login` (the login screen runs before any session of the person exists, so there is no session to ask about). Both can be added after the `sudo` and `session` rule has been tried.

### Amendment 2026-12-01 (accepted): Howdy runs in a face helper of its own

The second part of the amendment of 2026-11-19 has the Agent start [Howdy](../arc42/12-glossary.md#howdy), the face-recognition program, as its own child, and says that the child inherits the Agent's [AppArmor](../arc42/12-glossary.md#apparmor) profile because the kernel would not let it enter a narrower one. That made Howdy as powerful as the Agent. The [security review of 22 November 2026](https://linuxhello.github.io/security-review.html) rated this finding R-08 and said what follows from it. This amendment moves Howdy out of the Agent.

In plain words: Howdy looks at pictures from a camera before anyone has signed in, and it is a large Python program with image libraries under it. Suppose a crafted picture could make it run code. As a child of the Agent, that code would run with the Agent's account, so it could:
- rewrite the file that counts a user's wrong PINs;
- put its own PIN record in place of a user's, and then sign in as that user with a PIN it chose;
- talk to the TPM provider and to the system bus as the Agent.

Now Howdy runs in a service of its own that has the camera and nothing else.

1. **A [face helper](../arc42/12-glossary.md#face-helper), started by systemd for each check.** A socket, `/run/linuxhello-face/face.sock` (`linuxhello-face.socket`), is owned by root and the Agent's group, mode 0660, so no other program can ask for a face check and make the camera look. For each connection, [systemd](../arc42/12-glossary.md#systemd-systemd-service), the service manager, starts one instance of `linuxhello-face@.service`. The connection becomes the instance's input and output. At most four checks run at once.
2. **The exchange.** The Agent sends the account name of the person signing in and a newline. The helper, `linuxhello-face-helper` (a new Rust crate, container `faceHelper`), checks that it is an account name: up to 32 bytes, a lower-case letter or `_` first, nothing that could be an option or a path. It then runs Howdy's compare script as `/usr/bin/python3 -E -s /lib/security/howdy/compare.py <name>`, with an empty environment, and answers with one byte, Howdy's exit code. Python's `-E` keeps it from reading `PYTHON*` environment variables, and `-s` from loading packages from a user's home directory. Python is not started isolated (`-I`): that would also remove the script's own directory from the import path, and Howdy's compare script imports its sibling modules `snapshot` and `recorders.video_capture` from there ([spike 0008](../spikes/0008-howdy-interface.md)). That directory belongs to root. The meanings of the codes are unchanged. The answer 255 means Howdy could not run, ran past 60 seconds, or was ended by a signal; the Agent, as for any code it does not know, takes it as "face unavailable".
3. **Cancel by hanging up.** When the sign-in ends another way, the Agent closes the connection. The helper sees that within 50 milliseconds and ends Howdy, so the camera is not held for nobody. The unit also stops any check after 90 seconds.
4. **What the helper's service has.**
   - **What it may use:** the camera (`DeviceAllow=char-video4linux rw`), Howdy's files and Python.
   - **What it cannot reach:** no capability, no network, no system bus, no other device. The Agent's state directory, the Agent's sockets, the TPM provider's socket and the admin policy are made inaccessible in the unit, and denied again in the helper's profile, `linuxhello-face-helper`. The helper refuses to run unless that profile enforces it, and so does the unit.
   - **Why the profile can be entered now:** systemd starts the helper directly, so the "no new privileges" boundary that stopped Howdy from entering a profile of its own under the Agent is not in the way.
5. **It runs as root, with no capability.** Howdy keeps its face models readable by root only, and the owner of a file needs no capability to read it. The empty capability set, the profile, which also denies `/etc/shadow` and home directories, and `ProtectSystem=strict` take away everything else root could do. A dedicated user would need the models to be readable by a group, which is a packaging change of Howdy's.
6. **The Agent loses what Howdy needed.** The Agent's profile no longer allows Python, Howdy's files or the camera. The Agent starts no program at all. The three memory-placement system calls that Howdy's libraries need move from the Agent's unit to the helper's.
7. **What is tested.**
   - **Done:** the helper's own tests against stand-ins for Howdy; the Agent's tests against a stand-in helper; and the `confinement` CI job on a real systemd with a stand-in for Howdy. That job checks where Howdy runs and that it cannot reach the Agent's state, its sockets, the bus, the network or `/etc/shadow`.
   - **Not yet done:** a run with a real camera and Howdy (linux-hello#273).
8. **Tests the code names:**
   - `only_an_account_name_is_accepted`, `a_name_that_is_not_one_runs_nothing_and_gets_no_answer`, `when_the_agent_hangs_up_howdy_is_ended_at_once`, `howdy_is_asked_about_the_name_sent_and_nothing_else`;
   - `the_agent_starts_no_program_and_reaches_howdy_only_through_the_face_helper`, `cancelling_hangs_up_on_the_helper_at_once`;
   - in the `confinement` job: `howdy_runs_in_the_face_unit_under_the_helpers_profile` and `howdy_cannot_reach_the_agents_state_its_sockets_the_bus_or_the_network`.

The fingerprint path does not change: fprintd is a service of its own already, reached over the bus.

### Amendment 2026-12-02 (accepted): the face helper records and deletes face models in a second service

The settings page lets a person record their face, test it and delete it, without running `howdy add` themselves ([ADR-0027](0027-settings-page-calls.md), point 3, which decides the four Agent calls `HasFace`, `EnrolFace`, `TestFace` and `DeleteFace`). Recording and deleting write Howdy's face models, the files in `/lib/security/howdy/models/` that say what each user's face looks like. Only root may write them, so the Agent needs the [face helper](../arc42/12-glossary.md#face-helper) for this as well. This amendment, decided on the maintainer's standing approval of the lead's recommendations, says how. It answers [linux-hello#315](https://github.com/LinuxHello/linux-hello/issues/315) for the helper; the Agent's calls follow in a second change.

In plain words: the service that checks a face at sign-in looks at camera pictures that nobody has vetted. If it could also write face models, code reached through a crafted picture could add the attacker's face to another user's model and later sign in as them. So the helper gets a second service, used only for recording and deleting, and only that service may write the models. The Agent asks it only after the person typed their PIN (ADR-0027).

1. **Two roles, chosen by the unit.** The helper runs in one of two roles. Its unit passes the role as the only argument, and the Agent's request cannot change it.
   - **check**, as before: socket `/run/linuxhello-face/face.sock`, unit `linuxhello-face@.service`, profile `linuxhello-face-helper`, at most four at once. It answers `check <name>` (one face check, Howdy's exit code) and `has <name>` (0 when the user has a face model, 1 when not). Its unit and profile may read the models and write nothing; the profile denies writing them explicitly.
   - **enrol**, new: socket `/run/linuxhello-face/enrol.sock` (`linuxhello-face-enrol.socket`), unit `linuxhello-face-enrol@.service`, profile `linuxhello-face-enrol`, one at a time because the camera has one owner. It answers `add <name>` (record a model) and `clear <name>` (delete all of the user's models). The unit and the profile are the check role's, with one difference each: `ReadWritePaths=` and a profile rule for the model folder. A unit test compares the two profiles rule by rule, so a rule added to one and not the other fails.
   Both sockets are owned by root and the Agent's group, mode 0660.
2. **The exchange changes from a name to a line.** The Agent sends a verb, one space, the account name and a newline, at most 38 bytes. The name rule is unchanged. A verb of the other role, an unknown verb, or anything else is refused without an answer, and nothing is run. Hanging up still ends Howdy at once.
3. **Recording runs Howdy's own command.** `add` runs `/usr/bin/python3 -E -s /lib/security/howdy/cli.py add -y -U <name>`: Howdy's `howdy add`, without a question (`-y`), for the named account, with `SUDO_USER` set to that name because Howdy's program refuses to run without it. Howdy ends `howdy add` with exit status 1 for every failure and says why only in text, so the helper reads the end of what it printed, as Howdy 2.6.1 words it ([spike 0008](../spikes/0008-howdy-interface.md)):

   | Answer | Meaning | Howdy's text |
   | :-- | :-- | :-- |
   | 0 | a model was recorded | exit status 0 |
   | 20 | no face, or more than one | "No face detected", "Multiple faces detected" |
   | 21 | the camera saw only dark or black pictures | "too dark", "black frames" |
   | 2 | Howdy recorded nothing for another reason | any other failure |
   | 255 | Howdy is not installed, could not run, ran past 60 seconds, or was ended by a signal | — |

   This text is a contract with Howdy's version: a test pins the wording, and a new Howdy must be checked against it.
4. **Deleting and asking need no Howdy program.** `clear` removes the user's model file, `<name>.dat`, as `howdy clear` does; a user without one is done too. `has` is true when that file exists and is not empty; Howdy deletes the file when its last model is removed. Both answer 255 when Howdy is not installed.
5. **The model folder.** Howdy makes `models/` on its first recording, which `ProtectSystem=strict` would stop. The recording unit therefore makes the folder outside its sandbox before the helper starts, without `-p`, so that it is made only where Howdy is installed.
6. **What is tested.** The helper's unit tests run stand-ins for Howdy for every answer above and every refusal; the profile and unit tests check both roles. The `confinement` CI job, on a real systemd, checks that the check role cannot write a model, that a recording runs in the recording unit under its profile and writes only the named user's model, that `has` and `clear` work through the sockets, and that each socket refuses the other's verbs. Not yet tested: a real camera and Howdy (linux-hello#273).

The test names: `a_verb_of_the_other_role_is_refused`, `the_check_profile_writes_no_face_model`, `the_recording_profile_is_the_check_profile_plus_writing_the_models`, `only_the_recording_unit_may_write_the_face_models`, `a_recording_without_a_face_says_so`, `a_recording_in_the_dark_says_so`, `clearing_deletes_only_that_users_models`, `has_says_whether_the_user_has_a_model_file`; in the `confinement` job `the_face_check_cannot_write_a_face_model` and `a_recording_runs_in_the_recording_unit_and_writes_the_users_model`.

### Amendment 2026-12-04 (accepted): the face helper enforces `face_requires_ir`

The policy setting `methods.face_requires_ir` says that only a face seen by an [infrared camera](../arc42/12-glossary.md#infrared-ir-camera) counts ([section 8, policy](../arc42/08-policy.md)). It matters because Howdy, the program that recognises the face, has no check that the face is alive: an ordinary colour webcam can be fooled by a printed photograph or a phone screen far more easily than an infrared camera, which sees the face in its own infrared light. The setting is on by default. Until now nothing enforced it: Howdy tells Linux Hello only whether a face matched, not what camera it used, so a machine whose Howdy was set up with a colour webcam signed people in with that webcam while the policy said it must not ([linux-hello#141](https://github.com/LinuxHello/linux-hello/issues/141), point 3). This amendment says how the [face helper](../arc42/12-glossary.md#face-helper) enforces it. The maintainer chose this option, (a) on the issue, on 2026-12-04, over a camera library that needs extra build tools in every build, and over dropping the setting.

In plain words: before Howdy looks at a face, the face helper asks the camera Howdy will use which kinds of picture it can deliver. A camera that can deliver greyscale pictures, as infrared cameras do, counts as infrared. If it cannot, and the policy asks for infrared, Howdy is not started and the face does not count.

1. **The Agent asks for infrared.** For each sign-in, and for each test and recording on the settings page, the Agent reads the user's [policy](../arc42/12-glossary.md#policy-routing-policy), the administrator's rules merged with the user's own. When `face_requires_ir` is true, or not set, or the policy could not be read (fail closed), it ends the request line with ` ir`: `check anna ir`, `add anna ir`. The line is now at most 41 bytes. Only `check` and `add` take ` ir`; `has` and `clear` run no camera and refuse it.
2. **The helper asks the camera.** With ` ir`, the helper reads `device_path` in the `[video]` section of Howdy's `config.ini` (`/lib/security/howdy/config.ini` for Howdy 2.6, then `/etc/howdy/config.ini` for Howdy 3) and opens that device. It asks the device for its picture formats with the [V4L2](../arc42/12-glossary.md#v4l2-video4linux) request `VIDIOC_ENUM_FMT`, one [`ioctl`](../arc42/12-glossary.md#ioctl) per format, and closes it before Howdy starts. The camera counts as infrared when one format is greyscale: `GREY`, `Y10`, `Y12`, `Y14`, `Y16`, their packed forms, or the interleaved stereo forms `Y8I`, `Y12I` and `Y16I` (see [pixel format](../arc42/12-glossary.md#pixel-format)).
3. **The answers.** A camera with no greyscale format is answered with 22, a new answer, and Howdy is not started. A settings file that names no camera, or a camera that cannot be opened or asked, is answered with 255, the answer for "could not run". For a sign-in both make the face method unavailable, so the other methods go on and nobody is signed in by the face. For the settings page's test and recording, 22 is a failure with a new reason, `not-infrared`, an additive change to the closed set of reasons of [ADR-0014](0014-agent-bus.md), as [ADR-0027](0027-settings-page-calls.md) added three; the page tells the person that their camera is not an infrared one.
4. **A fourth module with `unsafe` code.** Rust cannot check that a structure passed to the kernel has the layout the kernel expects, so every `ioctl` is `unsafe`. The call is kept in one module, `crates/linuxhello-face-helper/src/camera.rs`, which holds only it: a copy of `struct v4l2_fmtdesc` with a compile-time check of its size, and one loop. It uses `rustix`, which the helper already depends on. The module is on the allow-list `scripts/ci/unsafe-allowlist.txt`, the helper's library root denies `unsafe_code` instead of forbidding it, and the helper's program still forbids it. This widens invariant 4 of linux-hello's AGENTS.md from two audited modules to three: the PAM entry points, the Agent Link's cxx-qt bridge ([ADR-0028](0028-plasma-agent-backend.md)) and this one. In the C4 model it is the `faceCamera` component of the face helper.
5. **What it does not promise.** The test is of what the camera's driver offers, not of the light it sees. A colour camera whose driver also offers greyscale would pass, and an infrared camera whose emitter is broken would pass the test and then show Howdy dark pictures, which Howdy refuses as too dark. The setting therefore keeps out the common mistake, Howdy set up with the laptop's colour webcam, and not a determined attacker with their own hardware.
6. **What is tested.** The helper's unit tests run stand-ins for the camera: a colour camera is refused for `check` and `add` and Howdy is not started, an infrared camera runs Howdy, a camera that cannot be asked is 255, a line without ` ir` asks no camera, and ` ir` after `has` or `clear` is refused. The Agent's tests check that the default policy, and a policy that cannot be read, ask for infrared, that an administrator's `face_requires_ir = false` does not, and the new reason on the bus. The `ioctl` itself was checked by hand against one infrared camera and two colour webcams, and returned the formats `v4l2-ctl --list-formats` lists. Not yet tested: Howdy and a real camera on the test machines (linux-hello#273).

The test names: `face_is_refused_when_the_camera_is_not_infrared`, `an_infrared_camera_runs_howdy`, `a_camera_that_cannot_be_asked_is_not_run`, `without_ir_the_camera_is_not_asked`, `ir_is_only_for_check_and_add`, `only_a_camera_with_a_greyscale_format_is_infrared`, `howdys_camera_is_read_from_its_settings`, `a_file_that_is_not_a_camera_has_no_formats`; in the Agent `the_policy_asks_for_infrared_unless_it_says_otherwise`, and the `not-infrared` rows of `a_face_test_signs_nobody_in` and `a_face_recording_reports_why_it_failed`.

### Amendment 2026-12-07 (accepted): the face check runs as an account of its own

Point 5 of the amendment of 2026-12-01 has the face check, `linuxhello-face@.service`, run as root with no capabilities, because each user's face model is readable by root only. That leaves the [AppArmor](../arc42/12-glossary.md#apparmor) profile as the only wall between code that a crafted camera picture might run inside Howdy and the many files root owns (threat T23 in linux-hello's `docs/security/threat-model.md`). [Spike 0510](../spikes/0510-howdy-as-its-own-user.md) tested in the VM how the face check can run as an ordinary account instead. This amendment records what it found. The maintainer accepted it on 2026-12-08; the account name `linuxhello-face` is part of that decision. It is built in [linux-hello#525](https://github.com/LinuxHello/linux-hello/issues/525).

In plain words: the face check gets an account of its own, and Linux Hello lets that account's group read Howdy's face models and nothing else of root's. If code got into the face check, normal file permissions would stop it from reading root-only files such as `/etc/shadow` and from writing any file root owns, even where the profile has a gap.

1. **A system account, `linuxhello-face`,** with a group of the same name, made by `linuxhello.sysusers`. The face check's unit runs as it (`User=` and `Group=linuxhello-face`), with the group `video` added (`SupplementaryGroups=video`) for the camera. It keeps every other restriction it has today, the empty capability set included.
2. **The model folder belongs to that group.** Before each check, the unit runs one command as root, outside its sandbox (`ExecStartPre=+`): it makes Howdy's model folder if it is missing, gives the folder and every `*.dat` model in it to the group `linuxhello-face`, and sets them to 0750 and 0640. The group may read the models and may not write them; only root, in the recording unit, writes them. Doing this before every check, rather than once at installation, covers models written by the recording unit (whose umask makes them root-only), models written by `howdy add` run by hand, and folders made later. The folder is the one the helper already uses, next to whichever of Howdy's settings files exists (`/etc/howdy/models` for Howdy 3, `/lib/security/howdy/models` for Howdy 2).
3. **Howdy is not changed.** Howdy's paths are fixed in its code and stay as they are; nothing points it elsewhere. Howdy's package does not ship the model folder, so an upgrade of Howdy does not reset its group.
4. **The recording unit stays root.** `linuxhello-face-enrol@.service` records and deletes models after the person typed their PIN (amendment of 2026-12-02). It is unchanged.
5. **What it does not change.** The face check can still read every user's face model, as it can as root today: it learns whose face to check only after it starts, so it cannot be given one user's model alone. That is why [systemd credentials](../arc42/12-glossary.md#systemd-credential), which systemd loads when a service starts, do not fit (spike 0510). A *dynamic user*, an account systemd makes up for each start, was tested too and not chosen: the C library looks such an account up through `/run/systemd/userdb/`, which the profile denies, and the account takes the unit's name, so no group of that name may exist.
6. **What is tested.** In the VM with Howdy 3.0.2 and the loopback camera, all eight checks of `scripts/ci/face-real.sh` passed with the face check as `linuxhello-face`, at the same speed as with root (spike 0510). Still to build and test: the account in `linuxhello.sysusers`, the unit's settings, the profile and unit tests, a check in the `confinement` CI job that the face check cannot read a root-only file, a check in `face-real.sh` that Howdy runs as `linuxhello-face`, and Howdy 2.6.

The test names, to be written with the change: `the_face_check_runs_as_its_own_account`, `the_face_models_are_readable_by_the_face_checks_group_and_written_by_root_only`; in the `confinement` job `the_face_check_cannot_read_a_root_only_file`; in `face-real.sh` `the_real_howdy_runs_as_the_face_checks_own_account`.

### Amendment 2026-12-24 (accepted): `sudo` in a terminal that Plasma started asks for the PIN

Plasma starts the programs of its menu, a terminal included, through the user's *service manager* (`systemd --user`, the part of systemd that runs a user's own services). Such a program belongs to no [logind](../arc42/12-glossary.md#logind) session with a [seat](../arc42/12-glossary.md#seat). The module's own check, described at the start of the amendment of 2026-11-23, therefore answered "not here", and `sudo` in a Plasma terminal asked for the account password and never for the PIN. On a text console, where `sudo` had been tried, it worked ([issue 749](https://github.com/LinuxHello/linux-hello/issues/749)).

1. **What changes.** For the contexts `sudo` and `session` the module also asks the Agent when both of these are true: the process runs under its user's service manager, which the module reads from `/proc/self/cgroup` (the kernel's record of the group systemd put the process in), and the graphical session that logind names for that user has a seat, is not remote and is in front.
2. **What does not change.** The Agent's check stays as it is. logind names no session for such a process, so the Agent offers the PIN only and starts no sensor.
3. **What this lets in.** A shell over SSH can start a program under the same service manager. While the user also has a session in front at this machine, that program now gets a question for the PIN. It gets no fingerprint and no face, so the person at the machine cannot be matched for it. The amendment of 2026-11-23 already allows the PIN from anywhere.
4. **No interface change.** This is not a one-way door.
5. **Test:** `a_program_of_the_service_manager_counts_only_beside_a_local_session`.

The second part below decides whether a finger works for `sudo` in such a terminal.

### Amendment 2026-12-24, second part (accepted): a finger for `sudo` in a terminal that Plasma started

The first part left such a terminal with the PIN only. This part changes the Agent's check of the amendment of 2026-11-23, so that a finger works there as it does on a text console ([issue 750](https://github.com/LinuxHello/linux-hello/issues/750)).

1. **The rule.** When logind names no session for the process, or names the service manager's own, the Agent asks logind which user the process belongs to. It starts a sensor only when all of these are true: that user is the one who is asked for; the user's own session has a [seat](../arc42/12-glossary.md#seat), is in front and is not locked; and none of the user's sessions is remote. In every other case it offers the PIN only and writes the audit record as before.
2. **Why a remote session matters.** A shell over SSH can start a program under the same service manager, and logind then says the same about it as about a terminal on the screen. While such a session is open the Agent cannot tell them apart, so nobody gets a sensor this way.
3. **Why a locked screen matters.** Otherwise the finger that unlocks the screen could answer a `sudo` that waits behind it.
4. **What stays open.** Somebody who gets in over SSH can leave a program behind under the service manager. After the SSH session has ended, that program can ask for a finger while the user works at the machine. The user sees no question they expect, but a finger that happens to touch the reader then answers it. The maintainer accepted this risk with option A.
5. **One more question to logind.** The Agent's AppArmor profile gains `GetUserByPID` of `org.freedesktop.login1` and nothing else. `ListSessions` and the facts of a session were allowed already. All questions share the limit of 500 milliseconds.
6. **Tests:** `a_program_of_the_service_manager_gets_a_finger_beside_a_local_session`, `a_program_of_the_service_manager_gets_no_sensor_while_a_remote_session_is_open`, `a_program_of_the_service_manager_gets_no_sensor_without_the_users_own_open_session`, `a_program_of_another_users_service_manager_gets_no_sensor`.

### Amendment 2026-12-26 (accepted): an empty Enter waits three seconds, and a wrong PIN ends the attempt

**In one sentence:** after an empty Enter the module looks at the sensor for three seconds and then asks for the PIN again, and a wrong PIN is reported at once.

A lock screen asks its question through [PAM](../arc42/12-glossary.md#pam), the part of Linux that programs use to check who somebody is. Under the amendment of 2026-11-21 an empty Enter means "I use the sensor": the module stops asking and waits up to 30 seconds for the fingerprint reader. During that time KDE's lock screen still shows its password field, but no question is open, so what the person types goes nowhere. Somebody who wakes the screen with Enter and then types the right PIN stays locked out for half a minute. This was seen on a computer with a real reader and reproduced in a virtual machine ([issue 755](https://github.com/LinuxHello/linux-hello/issues/755)). A wrong PIN has the same effect while the reader still waits.

1. **An empty Enter waits 3 seconds, not 30.** When the sensor has not answered by then, the module asks for the PIN again. The Agent's methods keep running, so a finger that matches while the question is open counts as soon as the person presses Enter.
2. **A second empty Enter goes to the account password.** The module answers "unavailable", as it does today after 30 seconds. Before that it listens for one more second, so that a finger that matched while the second question was open, or just before the Enter, still signs the person in. The person reaches the password sooner; no new way to it is opened.
3. **A wrong PIN ends the attempt at once,** with "Wrong PIN." and a refusal. The program can then ask again. A refusal never leads to the password question of the same attempt (property P-32 in the security properties).
4. **How the module knows that a PIN was wrong.** Today it concludes this when `pin` disappears from the list of running methods (`ActiveMethods`). That is not enough here. When a policy asks for two factors, `pin` also disappears after a *right* PIN, because the Agent goes on to the second factor. The module therefore reads the signal `MethodEnded` ([ADR-0014](0014-agent-bus.md), second amendment of 2026-11-22), which the Agent already sends just before and which says how the PIN ended. Only `matched` lets the attempt go on; after `locked-out` the module says how many minutes are left, as it does now. ADR-0014 allows no client to grant anything on this signal, and that holds: here it can only refuse or keep waiting, and `Result` alone signs a person in. Without that signal the module behaves as it does today.
5. **What is lost.** Today somebody who mistypes the PIN can still touch the reader in the same attempt. After this change they touch it in the next one.
6. **What stays.** The wait after a PIN was sent is still 30 seconds, and the whole module still never takes longer than 120 seconds. No D-Bus interface changes.
7. **What this does not solve.** A finger still needs Enter. Text typed during the three seconds may still be lost, because no question is open then; whether KDE keeps it has not been checked. Unlocking by touch alone needs Linux Hello in KDE's separate fingerprint service, which is a design of its own.
8. **Tests the code will name:** `an_empty_answer_asks_again_when_the_sensor_stays_silent`, `a_second_empty_answer_gives_the_password`, `a_finger_that_matched_before_the_second_empty_enter_signs_in`, `a_wrong_pin_ends_the_attempt_at_once`, `a_right_pin_with_a_second_factor_left_is_not_a_wrong_pin`. The test `a_wrong_pin_then_a_finger_that_matches_still_signs_in` states the behaviour that point 5 gives up, and goes.

### Amendment 2026-12-26, second part (accepted): an answer that comes after the attempt has ended opens a new one

**In one sentence:** when somebody answers the question after the Agent has already given up waiting, the module starts again with that answer instead of losing it.

KDE's lock screen starts the sign-in when the screen wakes, not when somebody types. A bumped mouse is enough. From then on the Agent waits 60 seconds for a PIN, a finger or a face, and then ends the attempt. The module cannot notice this, because it is waiting for the person's answer and a [PAM](../arc42/12-glossary.md#pam) question cannot be taken back. A PIN typed after that minute therefore reaches an attempt that is over: the Agent throws it away, without counting it, or, after about 90 seconds, the module does not send it at all. The module answers "unavailable", and KDE shows the same field again, now for the account password. The person sees no difference, types the PIN once more, and is told that it is wrong. A finger has the same fate: nobody reads the sensor any more, and the Enter that follows leads to the password. The lost PIN was reproduced in virtual machines on Ubuntu 24.04 and 26.04 ([issue 758](https://github.com/LinuxHello/linux-hello/issues/758)); the lost finger follows from the code and has not been tried.

1. **The module looks before it uses an answer.** When the person has answered, it first reads what the Agent has sent in the meantime. If the attempt ended because its time ran out, or its prompt was closed, the module closes the old prompt and opens a new one, with a new identifier and the same context.
2. **A PIN is used in the new attempt.** The module sends it when the Agent says that the PIN is one of the running methods. If the Agent does not offer the PIN there, for example because it is locked, the PIN is wiped and not sent, and the module goes on as in any first attempt.
3. **An empty Enter counts as the first one of the new attempt.** The sensor runs again, for the three seconds of the first part of this amendment, and then the module asks once more. The second empty Enter still leads to the account password, also when the two are minutes apart.
4. **Nothing else counts as "ended".** If the Agent has already said that a finger or a face matched, that is the answer, as today. A lockout, a refusal and an Agent that has left the bus also keep their answer of today.
5. **The 120 seconds count from the answer that opened the new attempt.** Every wait without a person stays as short as it is. No limit is added on how long a question may stay open; there is none today either, because only the program that asks can close it.
6. **What this means for security.** A PIN is still sent to one attempt only and counted once by the TPM: the module never sends the same PIN twice, also when it cannot tell what became of it. A new attempt needs an answer from the person each time, so nothing repeats by itself: at most two empty answers and one PIN. The Agent applies the policy, the lockout and its check of where the person is ([amendment of 2026-11-23](#amendment-2026-11-23-accepted-the-agent-checks-the-callers-logind-session-before-it-starts-a-sensor)) to the new attempt as to any other. Only `Result` signs a person in, and a refusal still never leads to the password question.
7. **An Enter pressed too early does not answer the second question.** KDE keeps an Enter that is pressed while no question is open and gives it to the next one. An empty answer within 200 milliseconds after the second question is therefore passed over, once. This is already built ([linux-hello#757](https://github.com/LinuxHello/linux-hello/pull/757)) and is written down here.
8. **What this does not solve.** When the attempt ends in the instant between the look and the sending, the PIN is lost as it is today. A finger that touches the sensor after the minute, before Enter, is still not read; it has to touch again within the three seconds. An Agent that restarted in the meantime still leads to the password.
9. **Tests the code will name:** `a_pin_typed_after_the_attempt_ended_is_used_in_a_new_one`, `an_empty_answer_after_the_attempt_ended_starts_the_sensor_again`, `two_empty_answers_give_the_password_across_attempts`, `a_pin_is_never_sent_to_two_attempts`, `a_result_other_than_a_timeout_opens_no_new_attempt`, `signals_of_the_old_prompt_do_not_reach_the_new_attempt`.

**Considered and not chosen:**

- *A new attempt for a PIN only; an empty Enter after the minute goes to the password.* Smaller, but the person who uses a finger is left with the same surprise.
- *A longer attempt in the Agent, for example ten minutes.* The fingerprint reader stays taken and the camera stays on all that time because somebody bumped the mouse, and the same fault returns after ten minutes.
- *Leaving it.* The first PIN is lost whenever the screen woke more than a minute earlier, and the second is refused as a wrong password.

### Amendment 2026-12-26, third part (accepted): at SDDM the account password is tried first

**In one sentence:** SDDM, the login screen of Kubuntu, checks what the person typed as the account password first, and only then as the PIN.

Decision 2 puts Linux Hello first and the account password after it. That works where the person sees a question and can answer it with an empty Enter to reach the password. SDDM is different. It has one field, never shows the question of a [PAM](../arc42/12-glossary.md#pam) module, and answers every question with the text the person typed before ([ADR-0016](0016-prompt-hosts.md), amendment of 2026-11-21). With the lines of decision 2 SDDM therefore gives the account password to Linux Hello as if it were a PIN. Linux Hello refuses it and counts a wrong PIN. Somebody who forgets the PIN could no longer sign in at SDDM. This was seen in virtual machines with Ubuntu 24.04 and 26.04 ([issue 765](https://github.com/LinuxHello/linux-hello/issues/765)).

| Option | For | Against |
| :-- | :-- | :-- |
| **A. The password first, then the PIN or a finger** | The account password always signs in; PIN and finger work too | A mistyped password counts as a wrong PIN |
| B. SDDM takes only the account password | Nothing changes | The PIN and a finger need Linux Hello's own login screen |
| C. The order of decision 2 at SDDM too | One rule everywhere | The account password no longer signs in |

**Decision: option A,** by the maintainer on [linux-hello#766](https://github.com/LinuxHello/linux-hello/issues/766).

1. **The lines.** `linuxhello-pam enable sddm` writes three lines into `/etc/pam.d/sddm`, directly before `@include common-auth`, Ubuntu's own password check:

   ```text
   auth [success=2 default=ignore] pam_unix.so nullok
   auth [success=ignore default=1] pam_localuser.so
   auth [success=done authinfo_unavail=ignore module_unknown=ignore default=die] pam_linuxhello.so context=login
   ```

2. **A right password changes nothing.** `success=2` skips the next two lines. It signs nobody in by itself: the password then goes through the rest of the file as if Linux Hello were not there. This matters for KDE Wallet, KDE's store for passwords, which gets the password from a later line and opens with it. With `success=done`, which was tried first, that line would be skipped and the wallet would stay closed.
3. **Accounts of another directory never meet Linux Hello here.** `pam_unix` checks the accounts of this computer. It cannot check the password of an account from a company directory, for example, so Linux Hello would take that password for a wrong PIN. `pam_localuser` asks whether the account is in `/etc/passwd`, and skips Linux Hello when it is not.
4. **What is neither is refused.** The third line is the line of decision 2, unchanged. A text that is neither the password nor the PIN signs nobody in. When Linux Hello is not available, Ubuntu's own check decides.
5. **For a finger** the person presses Enter in the empty field and touches the reader within the three seconds of the first part of this amendment. SDDM cannot be told to listen before that.
6. **Where this order applies.** Only at SDDM. `sudo`, the lock screen, the text console and Linux Hello's own login screen show the question and keep the order of decision 2.
7. **The packages.** `linuxhello-desktop` turns this on at its first installation where SDDM is installed, as it does for `sudo` and the lock screen. An upgrade from a version that could not do this turns it on too, if Linux Hello is on for `sudo` or the lock screen. No other upgrade turns it on.

**What this costs.**

- **A mistyped account password counts as a wrong PIN.** After several of them the PIN is locked for a while. The account password signs in even then.
- **An attacker at SDDM can try a password and a PIN with one text.** Both were open to them before, the PIN at the lock screen and the password at SDDM. Wrong PINs are still counted and limited by the Agent and the TPM.
- **Every PIN is first tried as a password.** Each sign-in with a PIN therefore leaves a line about a failed password check in the system's log. The line does not hold the PIN.
- **After a PIN or a finger the wallet stays closed,** because nobody typed the password that opens it.
- **SDDM says only "Login Failed",** whatever the reason.

**Tests:** the lines, and that removing them gives back the file byte for byte, in linux-hello's `packaging/deb/test-linuxhello-pam.sh`; signing in at a real SDDM with each method, with a locked PIN and with a stopped Agent, in linux-hello-workstation's `vm-test-debs-sddm-sign-in`. Not tested: an account of another directory, and the Plasma Login Manager, the newer login screen of Plasma 6.8, whose PAM file these lines do not touch.

### Amendment 2026-12-27 (accepted): at the login screen the camera waits for a PIN that is already typed

**In one sentence:** when somebody types their PIN at the login screen, the camera stays off.

The Agent, the Linux Hello system service, starts the face, the finger and the PIN at the same moment, and the first one that succeeds signs the person in (*Amendment 2026-11-19, second part*). SDDM, KDE's login screen, asks for the PIN before the sign-in starts. When the Agent starts the methods, the PIN is therefore already typed, and the camera runs beside a check that is about to end. The maintainer saw the camera's light go on at SDDM after typing a PIN ([linux-hello#788](https://github.com/LinuxHello/linux-hello/issues/788)). A camera that goes on without a reason costs trust.

| Option | For | Against |
| :-- | :-- | :-- |
| **A. In the context `login` the face waits half a second for a PIN** (chosen) | No camera light for a person who typed a PIN | A sign-in with the face at the login screen starts half a second later |
| B. The PAM module, Linux Hello's part in the sign-in program, tells the Agent that a PIN is coming | No wait | A new name on the bus, which cannot be taken back |
| C. As today | Nothing to build | The camera goes on for every sign-in at SDDM |

**Option A,** in these parts:

1. **Only in the context `login`** the face method waits up to 500 milliseconds before it asks the face helper to start the camera. When a PIN arrives for the same prompt in that time, right or wrong, the camera is not started. When none arrives, as after an empty Enter, it starts.
2. **The lock screen, `sudo` and a running session start the face at once,** as before. At the lock screen the question is open before anybody types.
3. **The fingerprint reader does not wait.** It has no light, and nobody notices it.
4. **Where two methods are needed** (`factors = 2`) the wait counts once. After the PIN has succeeded, the face starts at once.
5. **Nobody gets in who does not today.** No method is added and none counts for more. A face that was held back is neither a success nor a miss.

**What it costs.** At SDDM a wrong PIN now ends the attempt also when the person's face would have been recognised a moment later. They press Enter again. Linux Hello's own login screen has the same context, so there too the camera starts half a second later.

**Tests:** `a_pin_that_is_already_typed_keeps_the_camera_off`, `without_a_pin_the_face_starts_after_a_moment`, `the_lock_screen_starts_the_face_at_once`, `a_second_factor_after_the_pin_starts_the_face_at_once`. Built in [linux-hello#795](https://github.com/LinuxHello/linux-hello/pull/795). Not tested: a real SDDM with a real camera.

### Amendment 2026-12-27, second part (accepted): the word "password" asks for the account password, and so does a locked PIN

**In one sentence:** somebody who cannot sign in with Linux Hello types the word `password` in place of the PIN and is then asked for the account password.

The account password is the way around Linux Hello when something is wrong. Two things made that way hard to find, both seen when the maintainer walked through the use cases on a real computer ([issue 774](https://github.com/LinuxHello/linux-hello/issues/774)):

- **At KDE's lock screen** it took an empty Enter, three seconds and another empty Enter (amendment of 2026-12-26). The question says so, but KDE's lock screen in Plasma 6.6 never shows a [PAM](../arc42/12-glossary.md#pam) module's question. It shows a field named "Password", takes the PIN there, and calls the password a wrong PIN.
- **While the PIN was locked** `sudo` said "Your account password still works" and then asked for the PIN again, because a lockout ended the attempt as refused (amendment of 2026-11-21, point 5).

| Option | For | Against |
| :-- | :-- | :-- |
| A. The lock screen tries every text as the password first, as SDDM does | Nothing to know | The password becomes an everyday way in; one text tries both secrets |
| B. Keep the two empty answers and say them in a message | Little to change | Still a sequence with a wait |
| **C. The word `password` switches over** | A deliberate choice, without a wait | One more step, which the screen has to explain |

**Decision: option C,** by the maintainer on [linux-hello#805](https://github.com/LinuxHello/linux-hello/issues/805).

1. **The word.** When the answer to the question for the PIN is `password`, in any case and with or without spaces around it, the module answers `PAM_AUTHINFO_UNAVAIL`, and the next module asks for the account password. The word is never sent to the Agent and never counts as a wrong PIN. This holds wherever the module asks for a PIN. Two empty answers still work too.
2. **The word cannot be a PIN.** The Agent refuses it as a new PIN. Somebody who has it as a PIN already is asked for the account password and can then choose another PIN.
3. **A locked PIN.** At `sudo` and the text console `locked-out` is now `PAM_AUTHINFO_UNAVAIL`, with the message "Too many wrong PINs. Your PIN is locked for 3 minutes. Use your account password." While the PIN is locked, the module asks for no PIN: `GetPromptStatus` ([ADR-0024](0024-agent-status-interface.md), amendment of 2026-12-27) names `pin-locked` before the sign-in. The lock stops the PIN and nothing else, as [linux-hello#791](https://github.com/LinuxHello/linux-hello/issues/791) says. So where a finger or a face can be used, the question is "Account password (or touch the fingerprint sensor and press Enter): ". What is typed there never goes to the Agent: the module gives it to the next PAM module as the account password (the PAM item `PAM_AUTHTOK`), so nobody types it twice. Where nothing but the PIN could be used, the module gives way to the password at once. This changes point 5 of the amendment of 2026-11-21. The PIN stays locked. A wrong PIN that does not lock is still `PAM_AUTH_ERR` and never leads to the password by itself.
4. **KDE's lock screen keeps what was typed.** It empties its field only when an attempt fails, so the next answer is added to the last one. That is why the attempt that locks the PIN still fails there (`PAM_AUTH_ERR`), and the next one starts with an empty field that takes the account password. After the word `password` the module asks the person to clear the field. Found on virtual machines with Ubuntu 24.04 and 26.04.
5. **What the screen says.** Every question for the PIN ends with how to get to the password. In the context `unlock` the module also sends one message before the first question, which names what the lock screen takes and the word, because KDE shows messages and not questions.
6. **The PIN is not reset.** Signing in with the account password changes neither the PIN nor the passkeys. A new PIN without the old one stays the reset of [ADR-0027](0027-settings-page-calls.md).

**What this costs.** Somebody who types the account password without the word first still has it counted as a wrong PIN. After the PIN is locked, one more secret can be guessed in the same `sudo` call; the account password could already be tried there, after two empty answers.

**Tests:** `the_word_password_switches_to_the_password_and_is_not_sent_as_a_pin`, `the_lock_screen_is_told_in_a_message_what_it_takes`, `every_result_maps_to_its_pam_code`, `the_word_that_switches_to_the_password_cannot_be_a_pin`, `the_attempt_that_locks_the_pin_fails_at_the_lock_screen_to_empty_its_field`, `a_locked_pin_still_takes_a_finger_and_what_is_typed_is_the_password`, `a_locked_pin_with_nothing_else_to_use_goes_straight_to_the_password`, `a_refused_face_is_denied_also_while_the_pin_is_locked` in linux-hello. On KDE's lock screen in virtual machines, `vm-test-debs-lock` checks the word and the locked PIN with a finger and with the password. Not tested yet on a real computer.

### Amendment 2026-12-28: a finger or the face opens the lock screen without Enter

**In one sentence:** on KDE's lock screen a touch of the reader or a look at the camera opens the screen by itself, and the password field takes only what is typed.

**Why.** Today a finger or the face is recognised at the lock screen and then nothing happens until the person presses Enter. The maintainer saw the camera light up, thought it had failed, and got in 13 seconds later ([linux-hello#789](https://github.com/LinuxHello/linux-hello/issues/789)). The reason is how the lock screen asks. It runs several [PAM](../arc42/12-glossary.md#pam) services, lists of modules that check who somebody is. Linux Hello sits in the one named `kde`, behind the password field, and a module there waits for an answer to its question.

KDE has two more services, `kde-fingerprint` for a reader and, from Plasma 6.8, `kde-face` for a camera. They ask no question, and a yes from them opens the screen at once. Linux Hello switches them off today, so that KDE's own modules do not take the reader and the camera from the Agent (the design named in point 7 of the amendment of 2026-12-26).

| Option | For | Against |
| :-- | :-- | :-- |
| **A. Linux Hello answers in `kde-fingerprint` for the finger and the face, and in `kde` for the PIN** | A touch or a look is enough | Two sign-ins run at the same time, and the Agent has to keep them apart |
| B. Keep Enter, and say "Recognised. Press Enter." | Small | Still a key more than people expect; needs the message to arrive while the question is open |
| C. Leave it | Nothing to build | A success looks like a failure |

**Decision: option A.** Built, with the names of point 8, in [linux-hello#789](https://github.com/LinuxHello/linux-hello/issues/789); tested with stand-ins for the sensors.

1. **Two services, two tasks.** In `kde` the module asks for the PIN, as today, and starts no sensor. In `kde-fingerprint` it asks nothing and waits for the finger and the face together. One service is enough for both, so nothing depends on Plasma 6.8; `kde-face` stays switched off.
2. **A miss does not end the wait.** KDE starts the service again only after its password service has failed too, so the module lets the person try again by itself, within the limits the Agent has today for wrong fingers and faces.
3. **The wait has an end.** KDE cannot stop a service that asks no question. The module therefore gives up after two minutes, and the reader and the camera are free again. The camera looks once, at the beginning, and not for the whole time. After that a finger works again when the person has tried a PIN, or at the next lock.
4. **It never answers "unavailable" because time ran out.** KDE would leave the service out until the next lock. It gives that answer only when no finger and no face can be used, for example after a restart, when the PIN comes first ([ADR-0029](0029-biometric-unlock-tpm-policy.md)).
5. **The first of the two answers opens the screen.** The other sign-in is closed without counting as a failure.
6. **The PIN still needs Enter.** Only the person knows when it is complete.
7. **What does not change:** which methods the policy allows, how often a finger or a face may miss, and the check that somebody is at the computer. No D-Bus name changes.
8. **How the module says which of the two it is.** The call `Authenticate(prompt_id, context)` keeps its shape. For the lock screen its argument `context` may name a part behind a colon: `unlock:pin` for the service `kde` and `unlock:sensors` for `kde-fingerprint`. The PAM files give the module the same words (`context=unlock:pin`). Both parts use the policy of the context `unlock`, no other context has parts, and any other word is refused. Where KDE has no service for a reader (Plasma 5 on Ubuntu 24.04), the argument stays `unlock` and everything stays in `kde`.

**What was tried,** on 2026-12-28 with Plasma 6.6 on Ubuntu 26.04 in a virtual machine. A stand-in answered in `kde-fingerprint` in place of Linux Hello. KDE started it when a key woke the lock screen, not when the screen was locked, so no camera runs while the computer stands alone. Its yes opened the screen without Enter, also after a wrong password. After a no KDE did not start it again while the password field waited. The source of KDE's lock screen says the same (kscreenlocker 6.6.5). **Not tried:** Linux Hello itself in that service, a real reader, suspend and wake, and Plasma 5 on Ubuntu 24.04.

**What it costs.** A face now opens the screen of somebody who only pressed a key and looked at it; today Enter is a second sign that they want to get in. A policy that asks for two factors at the lock screen needs both parts in one sign-in, so there everything stays in `kde`, with Enter. A touch on a dark screen does nothing: a key or the mouse has to wake the lock screen first, and Linux Hello cannot change that.

**Tests the code will name:** `a_finger_in_the_sensor_service_opens_without_a_question`, `a_miss_in_the_sensor_service_waits_for_the_next_touch`, `the_sensor_service_gives_the_reader_back_after_two_minutes`, `time_that_ran_out_is_not_unavailable`, `the_password_service_starts_no_sensor_when_the_other_one_does`, `two_factors_stay_in_one_sign_in`.

### Amendment 2026-12-29 (accepted): what waits at the unlocked screen ends when it locks

Status of this amendment: accepted by the maintainer on 2026-12-29, when they asked for the fixes of the security review's update of that day ([the review](https://linuxhello.github.io/security-review.html), finding R-35).

**In one sentence:** when a person's screen locks, the Agent, the Linux Hello system service, ends every attempt of theirs that waits for somebody at the unlocked screen, and before a finger or a face counts it looks again whether they are there.

The second part of the amendment of 2026-12-24 starts no sensor for `sudo` while the screen is locked, because "otherwise the finger that unlocks the screen could answer a `sudo` that waits behind it". The check was made once, when the attempt began. A program could start `sudo` first and lock the screen afterwards: the fingerprint reader was then reserved for `sudo`, the lock screen did not get it, and the touch that should open the screen gave the program its answer. For a process inside a login session, such as a text console, the check did not look at the lock at all.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. End the attempt at the lock, and check again before a match counts** (chosen) | The reader is free for the lock screen at once, and a lock that the Agent hears late changes nothing | A `sudo` that waits in a terminal during a lock asks again afterwards |
| B. Only check again before a match counts | Smaller | The reader stays reserved for up to a minute, so the lock screen has no finger |
| C. No finger for `sudo` | Nothing to get wrong | Takes away what people use most |

1. **Which attempts.** Those for `sudo` and `session`, and those of KDE's administrator window ([ADR-0027](0027-settings-page-calls.md), amendment of 2026-12-29, second part). The login screen and the lock screen are not affected.
2. **What ends them.** A lock of the person's session and a suspend, both as logind, the systemd service that keeps the login sessions, reports them. When it is not known whose screen locked, everybody's attempts end.
3. **The second look.** When a finger or a face matched, and for every method in the administrator window, the Agent asks logind again. Unless the person and the program that asks are still in front of the unlocked screen, the attempt fails.
4. **A locked session is not "in front"**, for a process with a session of its own as for one that Plasma started.
5. **How it ends.** As a failure and not as "unavailable", so that `sudo` asks again and does not go on to the account password.
6. **What stays open.** Point 4 of the second part of 2026-12-24: a finger that touches the reader while the screen is open answers whatever waits at that moment.
7. **Tests:** `a_lock_ends_a_waiting_sudo_and_no_touch_counts_for_it`, `a_match_counts_only_while_the_person_is_still_at_the_unlocked_screen`, `a_lock_ends_what_waits_for_that_person`.

### Amendment 2026-12-30 (accepted): the lock screen gets a sensor only for a locked session at this machine

Status of this amendment: accepted on 2026-12-31, on the maintainer's decision the same day (option A on [linux-hello#932](https://github.com/LinuxHello/linux-hello/issues/932); proposed 2026-12-30). The maintainer confirmed option A later that day, after a test had shown that more stays open than the first text said (point 5). Decided, not yet built: the code is [linux-hello#929](https://github.com/LinuxHello/linux-hello/issues/929).

**In one sentence:** before the Agent, the Linux Hello system service, starts the camera or the fingerprint reader for the lock screen, it checks that the person's own session at this computer is locked and in front.

**Why.** A program that asks the Agent for a sign-in says what it is for, its *context*. For `sudo` and `session` the Agent already asks [logind](../arc42/12-glossary.md#logind), the systemd service that keeps one record per login session, whether the caller is at this machine (amendment of 2026-11-23). For `unlock`, the lock screen, that amendment left the question open. So a shell that somebody opened over SSH with a stolen key can call itself the lock screen and start that user's camera or reader. The person at the computer is then matched without having asked for anything, and a match opens the *unlock window*, the time in which a finger may release a passkey ([ADR-0029](0029-biometric-unlock-tpm-policy.md)). No key can be used by that alone. It is finding R-37, rated low, of the [security review](https://linuxhello.github.io/security-review.html).

The check for `sudo` cannot be used as it is. It refuses a locked session on purpose, and the lock screen asks only while the session is locked.

**What was measured** ([linux-hello#929](https://github.com/LinuxHello/linux-hello/issues/929)), with Plasma on Wayland in virtual machines with Ubuntu 24.04 and 26.04, while an SSH session of the same person was open:

- The lock screen's process belongs to no logind session. The user's *service manager* (`systemd --user`, the part of systemd that runs a user's own services) started it, and logind names the right user for it.
- logind says that the session at the screen is locked (`LockedHint`) as soon as the lock screen's process is there, and no longer after the unlock.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. A locked session at this computer** (chosen) | A shell over SSH that only calls itself the lock screen starts no sensor | A shell over SSH that goes through the user's service manager still gets one, with the screen locked or open |
| B. As A, and no sensor while any session of the person is remote | Closes that way too, as long as the attacker's SSH session is open | Whoever leaves an SSH session open has no finger and no face at the lock screen |
| C. No check, as today | Nothing to build | The finding stays |

1. **What is checked.** When `Authenticate` starts a prompt of the context `unlock`, or of its part `unlock:sensors` (the half of the lock screen that waits for a finger or a face without a question), the Agent asks logind about the process that the bus names. A process in a session of its own passes when that session has a [seat](../arc42/12-glossary.md#seat), is not remote, is in front and is locked. A process in no session passes when it belongs to the person who is to be recognised and that person has such a session.
2. **Another session does not matter.** An SSH session that is open at the same time changes nothing for the lock screen.
3. **What happens when the answer is no.** As for `sudo`: the Agent offers the PIN and nothing else, and writes one audit record with a fixed word for the reason. Where only the sensors were asked for, there is nothing to offer, and that part ends as it does today when no finger and no face can be used.
4. **Fail closed.** No answer from logind within 500 milliseconds, or one that the Agent does not understand, means no sensor. The PIN and the account password still open the screen.
5. **What stays open.** A shell over SSH can start a program through the user's service manager (`systemd-run --user`). logind cannot tell that program from the lock screen, so it passes while the screen is locked. It can pass while the screen is open too, because logind lets any program of the user mark the session as locked (`LockedHint`); the test on Ubuntu 24.04 showed this. The amendment narrows the finding and does not close it.
6. **What it can cost.** A lock screen that does not tell logind that the session is locked gets no finger and no face. Plasma tells it. A session on X11 and a lock screen after a suspend were measured on Ubuntu 26.04, and the rule fits both ([linux-hello#929](https://github.com/LinuxHello/linux-hello/issues/929)). They were not tried on 24.04, and other desktops were not tried at all.
7. **What does not change.** No D-Bus name and no call changes. The context `login` stays unchecked, because no session of the person exists yet at the login screen.
8. **Tests the code will name:** `a_shell_over_ssh_gets_no_sensor_as_the_lock_screen`, `the_lock_screen_gets_its_sensors_while_the_session_is_locked`, `an_open_ssh_session_does_not_take_the_finger_from_the_lock_screen`, `no_sensor_for_unlock_while_the_screen_is_open`, `a_logind_that_does_not_answer_leaves_the_lock_screen_the_pin`.

## Consequences

**Easier:** the code in the host process is small enough to review as a whole; a login never depends on an async runtime inside `sudo`.

**Harder:**

- Every login depends on the Agent being there, so its availability is a security and stability property in its own right (issue 145: activation, ordering, restart).
- With Linux Hello down, the account password alone satisfies a context that policy sets to two factors. This is the price of never locking the user out; the audit log records the fall-through ([issue 132](https://github.com/LinuxHello/linux-hello/issues/132)).
- The lock screen runs fingerprint and smartcard as separate PAM services in parallel with the password on Plasma ([spike 0007](../spikes/0007-pam-dbus-method-state.md)); how `pam_linuxhello` sits beside them is left to the prompt-host decision of [ADR-0016](0016-prompt-hosts.md).
- `workspace.dsl` and arc42 sections 5 and 8 change: the orchestrator is an Agent component, and the PAM module has no parallel methods of its own.
- The Agent depends on logind for face and fingerprint in the `sudo` and `session` contexts (amendment of 2026-11-23): without it, or on a machine that is not run by systemd, those two contexts offer the PIN only. Its bus policy and profile gain one narrow rule for `org.freedesktop.login1`.

**Follow-up:** briefs for the thin client with its deadlines, the Agent-side orchestrator, the shipped PAM snippets with `pam_unix` after the module, VM runs in the four contexts (login, unlock, `sudo`, console), and the model and arc42 changes.
