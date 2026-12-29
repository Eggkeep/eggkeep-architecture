---
type: adr
subject: Face enrolment and matching call Howdy as it is; a live preview is not part of 1.0
artifact: adr
status: accepted
owner: "@atterdag"
concepts: [howdy, face, enrolment, preview, camera]
tags: [adr, face]
sources: ["../spikes/0008-howdy-interface.md", "../spikes/0012-camera-rgb-ir-concurrent.md", "../arc42/08-crosscutting-concepts.md", "../arc42/02-constraints.md", "https://github.com/LinuxHello/linux-hello/issues/785", "https://github.com/LinuxHello/linux-hello/issues/784"]
date: 2026-11-08
---

# ADR-0015: Face capture, enrolment and preview

## Status

Accepted, 2026-11-08, on the maintainer's decision the same day (proposed 2026-11-08). Two amendments accepted 2026-12-27, on the maintainer's decision the same day (option A on [linux-hello#794](https://github.com/LinuxHello/linux-hello/issues/794)): a picture of the person before the recording, which the maintainer chose the same day (option A on [linux-hello#785](https://github.com/LinuxHello/linux-hello/issues/785); see *Amendment 2026-12-27*), and Linux Hello installing Howdy for a person who asks for it ([linux-hello#784](https://github.com/LinuxHello/linux-hello/issues/784); see *Amendment 2026-12-27, second part*).

## Context

The enrolment wizard (UX6, UX6a in [section 8](../arc42/08-crosscutting-concepts.md#user-experience)) shows a live camera preview with a guidance overlay driven by IR face detection, then captures and tests. [Spike 0008](../spikes/0008-howdy-interface.md) read Howdy v2.6.1 (MIT) and its unreleased 3.0 beta and found:

- **Match** works without PAM as a subprocess: `compare.py <user>` returns only an exit status.
- **Enrolment** works as a root-only CLI (`howdy add`) with text output, one encoding per model and no progress.
- **No preview and no detection results** are exposed to another process, in either version.

[Spike 0012](../spikes/0012-camera-rgb-ir-concurrent.md) found that RGB and IR streams start together unreliably on the Logitech BRIO (one camera tested).

Constraint C1 ([section 2](../arc42/02-constraints.md)) says reuse upstream and do not reimplement.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. Call Howdy as it is** (`compare.py` and `howdy add` as subprocesses); the wizard shows status text, not a live preview | Reuses Howdy; smallest change; keeps C1 and C4; nothing to maintain beyond the subprocess contract | No preview or overlay (UX6a not met); text output must be parsed; the contract can change in Howdy 3.0 |
| B. A Linux Hello capture-and-detect component, writing Howdy's model format so `compare.py` keeps working | Full UX6a; our own progress and error reporting | Reimplements enrolment with dlib and OpenCV; depends on Howdy's model format, which only the code defines; needs a second owner of the camera; breaks C1 |
| C. Contribute a library or machine-readable interface to Howdy | Reuse with a preview; helps others | Depends on upstream review and a release; Howdy 3.0 is a beta with no date |
| D. Replace Howdy with our own face recognition | Full control | The largest scope; face recognition quality and liveness are then ours |

## Decision

**Option A for 1.0.** The Face Client calls `compare.py` as a subprocess and trusts only its exit status. The Face Enrolment Module calls `howdy add` and `howdy` management commands through a privileged helper owned by the Agent, because they need root. The wizard shows guided text and the result of an immediate recognition test, not a live preview.

- **Camera.** While Howdy captures, only Howdy holds the IR stream; the module does not open the camera. This avoids the RGB and IR start-order failure of spike 0012. An RGB-only preview without an overlay would add little and is not built.
- **Contract.** The subprocess contract (exit codes, the CLI arguments, the model directory) is written down in a test that runs against the pinned Howdy version, so a change shows up in CI and not in the field.
- **Later.** Option C is the route to a preview: open a Howdy issue or pull request for detection results once the first release has shown whether the missing preview matters. Option B is not planned. Either needs a new ADR that supersedes this one.

### Amendment 2026-12-27 (accepted): a picture before the recording

When a person records their face, Linux Hello shows only the sentence "Look straight at the camera" while [Howdy](../arc42/12-glossary.md#howdy), the program that recognises faces, takes its pictures. The decision above left a live picture out of version 1.0 as of little use. The first recording with a real [infrared camera](../arc42/12-glossary.md#infrared-ir-camera) showed otherwise: nobody can see how they sit or where to look. This amendment adds a picture, but not during the recording.

A camera made for face sign-in has two sensors: an ordinary one for colour and an infrared one, which Howdy uses. On the one camera tested they often failed when both ran at once ([spike 0012](../spikes/0012-camera-rgb-ir-concurrent.md)). They therefore take turns, and it works like having a photograph taken:

1. **"Place your face like this."** The person sees themselves in colour, as in a mirror, with the outline of a head to fit into.
2. **"Hold still."** The person presses a button, and a short countdown runs.
3. **The picture stops, and only then does Howdy start.** The window closes the colour camera before it asks the Agent to record, so the rule above stays: while Howdy captures, no other part of Linux Hello has the camera open.
4. **The answer comes at once:** it worked, or it did not and what to do next. "Try again" goes back to step 1.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. The colour picture first, then the recording** (chosen) | People see how they sit; works on cameras that cannot run both sensors | The picture is gone for the seconds of the recording |
| B. The colour picture during the recording | Closest to Windows Hello | Failed in many runs of spike 0012, so the picture could spoil the recording |
| C. No picture, better words | Nothing to build | People keep guessing |

**Rules for the part that shows the picture:**

- **It runs as the person,** inside the setup wizard and the settings page. A person at the computer may already use its cameras, as every video-call program does. No service, no root and no new Agent call is involved.
- **The picture is only shown.** It is never written to a file, sent anywhere or given to Howdy. It proves nothing about who sits there; only Howdy's recording and check count.
- **The outline is a drawing in a fixed place.** The window does not look for a face in the picture, so there is still no face recognition of our own.
- **The camera is on only during steps 1 and 2.** It goes off when the window is closed, hidden or left for another step.
- **No colour camera, or one that does not start, is no failure.** The window says so in a sentence, and the recording goes on with words alone, as it does today.

**Not tried yet:** which part of Qt shows the picture (its module Qt Multimedia is the candidate), how the window tells the colour sensor from the infrared one, and how long a camera needs between the two. The implementation brief answers these first.

### Amendment 2026-12-27, second part (accepted): Linux Hello installs Howdy when asked

Howdy is not in Ubuntu's archive. Today a person has to find its download page, choose a file and install it in a terminal, and until now Linux Hello left that to them. The maintainer wants the face to come with the installation of Linux Hello. This part says under which conditions Linux Hello may install Howdy.

1. **Only when asked, and only with an infrared camera.** A command, `sudo linuxhello-face install`, does it; the one-command installation of Linux Hello ([linux-hello#782](https://github.com/LinuxHello/linux-hello/issues/782)) asks the person and then runs it. Without an infrared camera the command stops, because Howdy would be of no use there.
2. **Not as a dependency.** No package of ours requires or recommends Howdy. `apt` could not find it and would refuse to install Linux Hello.
3. **One version, checked.** The command downloads the version that Linux Hello was tested with from Howdy's release page and compares its checksum with the one in our package. If they differ it installs nothing. A newer Howdy arrives with a newer Linux Hello.
4. **Howdy stays as it is.** Its package is neither changed nor offered by us, as the decision above has it.

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. A command that installs one checked version when asked** (chosen) | One question instead of a search for a file; everybody runs the version that was tested | We follow Howdy's releases and update the version and the checksum |
| B. Only explain how, as today | Nothing to keep up to date | Most people never get as far as the face |
| C. Offer Howdy in our own package repository | `apt` does everything | We would be answerable for a package we did not build |

**What this means for security.** Installing Howdy runs its scripts as root, and they download more code, such as the library dlib, that nobody checks against a checksum. Our checksum covers the package file and not those downloads. That is so today for everybody who installs Howdy by hand; what is new is that Linux Hello starts it. The command therefore says before it begins that Howdy is another project's program and that it downloads more. On a computer where nobody asks for the face, nothing changes.

## Consequences

**Easier:** no face-recognition code of ours; Howdy updates come through the distribution; the camera has one owner at a time.

**Harder:**

- UX6a (RGB preview with IR-driven guidance) is not met in 1.0; [section 8](../arc42/08-crosscutting-concepts.md#user-experience) and the `Face Enrolment Module` and `Camera Stream Owner` components in [workspace.dsl](../workspace.dsl) must follow once accepted. The `Camera Stream Owner` stays only if a preview is built later.
- Howdy's model files, root-only CLI and absence of liveness checks are its properties, not ours; the security view of the face method rests on them.
- With the amendments of 2026-12-27, of which the installation of Howdy is built and the camera picture is not: the setup wizard and the settings page need a Qt module for the camera picture, and each new Howdy release has to be tested and its checksum updated by hand.
- Not verified: running `compare.py` as a non-root user, the model file permissions, and the Howdy polkit policies (spike 0008).
