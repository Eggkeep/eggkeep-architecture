---
type: adr
subject: Linux Hello lets the security chip forget a wrong PIN after ten minutes where nobody else has taken charge of the chip's settings
artifact: adr
status: accepted
owner: "@atterdag"
concepts: [tpm, lockout, dictionary-attack, lockout-auth, pin]
tags: [adr, security, tpm, pin]
sources: ["0024-agent-status-interface.md", "0027-settings-page-calls.md", "https://learn.microsoft.com/windows/security/hardware-security/tpm/tpm-fundamentals#anti-hammering", "https://github.com/LinuxHello/linux-hello/issues/831"]
date: 2026-12-28
---

# ADR-0036: The TPM forgets a wrong PIN after ten minutes, where its settings are free

## Status

Accepted, 2026-12-28, on the maintainer's decision the same day: option A of [linux-hello#831](https://github.com/LinuxHello/linux-hello/issues/831). The trial below then showed a cost that the question had not named, for disks that are encrypted with a PIN in the same chip. The maintainer confirmed the decision knowing that. Built with linux-hello#831 and tested on a software TPM; not tried on a real one.

## Context

The Trusted Platform Module (TPM) is a chip that keeps keys so that no program can copy them. It checks the PIN of Linux Hello, and it protects itself against guessing: it counts wrong tries, for the whole computer and for every program together. A right PIN does not lower the count. Only time does. At a limit the chip refuses every PIN until it has forgotten a try.

Three numbers decide how that feels, and each chip has its own: how many tries it allows, how long it takes to forget one, and for how long it refuses its own administration password after a wrong one. The administration password, called `lockoutAuth`, is what changes the three numbers. Many computers have none set; on others the installer of a system, or an earlier Windows, has set one.

On the computer we tested the chip allows 32 tries and forgets one every two hours. Linux Hello pauses the PIN at half of the tries ([ADR-0024](0024-agent-status-interface.md), amendment of 2026-12-28), so after a day of typing errors the PIN can be paused for hours, although it is right.

Windows sets the time to ten minutes, and did so together with a longer smallest PIN: since Windows 10, version 1703, a PIN for its disk encryption has at least six characters ([Microsoft's description](https://learn.microsoft.com/windows/security/hardware-security/tpm/tpm-fundamentals#anti-hammering)). Before that it was two hours.

**Tried on a software TPM (swtpm) on 2026-12-28,** with a limit of three tries, six seconds to forget one, and 600 seconds for the administration password:

- With no administration password set, the three numbers can be changed without any secret. With one set, the change is refused.
- After three wrong tries the chip refused the right one. Eight seconds later it had forgotten one and took the right one. So a lock ends after the time to forget one try, and not after the 600 seconds.

## Options

| Option | Pros | Cons |
| :-- | :-- | :-- |
| **A. Set ten minutes where no administration password is set** (chosen) | A pause lasts minutes; no secret is stored | Other programs that use the chip get the same shorter time; no help where somebody has set the password |
| B. Never touch the settings | Nothing changes for other programs | A pause can last hours |
| C. Set an administration password and keep it | Linux Hello could clear the count at once | The same password can erase the chip; it would lie on the disk |

## Decision

**Option A,** in these parts:

1. **When.** The TPM provider, the part of Linux Hello that talks to the chip, looks at the settings when it starts. If no administration password is set and the chip takes longer than ten minutes to forget a try, it sets ten minutes. A shorter time stays.
2. **What stays.** The number of tries and the third number are written back unchanged. Linux Hello sets no administration password and keeps none.
3. **With an administration password set,** the provider sends nothing. A wrong or empty one would count against it and block it for that third time, a day on the tested computer.
4. **It can be turned off,** by a setting of the provider's service, for an administrator who wants the chip's own time. The guide says how, and how to set the old time again: removing Linux Hello does not bring it back.
5. **It is said:** in the log when it happens, and in the guide.

## Consequences

**Easier:** a paused PIN comes back in minutes on most computers that Linux Hello can help.

**Harder:**

- **Guessing gets faster, for Linux Hello.** Somebody with the computer in hand can try about 144 PINs a day instead of 12. A PIN has at least six digits, so trying all million takes about 19 years.
- **Guessing gets faster, for others too.** Whoever unlocks their encrypted disk with a PIN in the same chip gets the same ten minutes. With six digits that is again about 19 years. With **four digits** it is about 70 days instead of more than two years. Linux Hello cannot reliably see whether a disk uses the chip that way, so the guide has to say it.
- One more command for the TPM is written by hand: `tss-esapi` 7.x does not have it. The library's own call replaces it as soon as there is one.

**Tests:** `a_long_time_to_forget_becomes_ten_minutes`, `a_shorter_time_is_left_alone`, `nothing_is_sent_to_a_tpm_with_an_administration_password`, `the_other_settings_are_written_back_unchanged`, `only_no_or_nothing_lets_the_time_change`.
