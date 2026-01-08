+++
title = "Full Disk Encryption on Linux - Where are we in 2026?"
date = "2026-01-05"
description = "Guide to emoji usage in Hugo"
tags = [
    "linux",
]
draft = true

+++

If you're running the latest version of Windows or macOS, your drives are likely fully encrypted without you even knowing.
By leveraging hardware security features, Windows Bitlocker and Apple's FileVault provide a practically seamless encryption solution.
I contend that for the vast majority of users, these solutions provide an excellent compromise between security and usability.

But what's the situation on Linux?

Unfortunately, Linux as a platform is highly fragmented.
It's much harder to leverage hardware security features that are commonplace on other operating systems, namely the Trusted Platform Module (or TPM).
This is a huge bummer because, while TPMs have problems, they solve a number of real problems for users and organizations.
But now in 2026, the Linux ecosystem surrounding disk encryption has improved so much that the security matches (and even exceeds) other platforms, but not without some pain points.

## The Threat Model

Security researchers may gawk at my contention that Windows Bitlocker with a TPM is secure.
Let me be clear, it is *not* perfectly secure.
In fact, in many cases, it's breakable with relative ease for an experienced and well-equipped attacker.

But for most people, perfect security isn't really what they need.
They're not trying to stop the NSA, they're trying to solve problems like these:

 - If my laptop gets stolen, I don't want the thief to access my files.
 - I don't want the computer repair technician to snoop on my PC.
 - When I sell my laptop, I don't want the next person to be able to recover my old documents.
 - I need to encrypt data at rest to comply with policy or regulation (e.g., HIPAA).

Bitlocker with a TPM (not even with a pin!) solves 100% of these.
These are real user needs.
Thieves are not going to use a TPM interposer to recover the key.
A repair technician is not going to install a UEFI bootkit.

## Usability meets Security

You can solve these problems without a TPM. Just use a secure-enough passphrase to unlock the drives with on boot.

This has significant tradeoffs.
While many users (myself included) are OK with typing in a long, secure passphrase to unlock drives, the reality is most users aren't.
And they will do silly things like sticky note the passphrase to their computer.
In my experience, even a TPM PIN is hard to manage at an enterprise scale (the last deployment I saw used a PIN of 123456 that put on a label on each laptop).

If you want to secure a server, you will be prompted for the disk encryption key early on in the boot process.
Your only options to enter this remotely is via remote KVM or by setting up a lite SSH daemon like Dropbear -- there's a chicken-and-the-egg problem where your normal SSH server is sitting on the encrypted volume.
For servers where unattended restarts are desired, this is a big problem. 

TPMs allows us to take advantage of **measured boot**.
It allows the operating system to verify each small component in the boot process hasn't been tampered with. 
Crucially, we can store the disk encryption keys in the TPM, and then instruct it to never release the keys to the operating system 

## The Linux Problem

The Linux kernel is open-source. It's decentralized. There is no one "vendor" of Linux -- there are thousands. 

