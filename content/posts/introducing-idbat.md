---
title: Introducing idbat, macOS Secure Enclave Passkeys
author: Noa Resare
date: 2026-12-11
---

Almost all Macs have excellent crypto hardware but unfortunately the iCloud Keychain solution that
comes with macOS prioritises usability over security, and there is no way to ensure that a Passkey
is never usable outside of the Secure Enclave, which provides hardware-backed security. Because of
this, and because I like understanding how thing works under the hood, I decided to write a
credentials provider for macOS that only stores its keys using the Secure Enclave, without any
cloud synchronisation.

So I built idbat. It comes as a small app that when first opened installs itself as a system extension
that provides Passkey AutoFill to any web browser or other app that integrates with it. I have tested
it successfully with Safari, Chrome and Firefox.

Obviously, this trade-off between security and convenience is not for everyone. If you lose your machine,
you lose your Passkeys. There is no backup.

Another advantage with writing your own is that you don't need to wait for some other piece of software
to support new crypto algorithms. You can do it yourself! So this morning I added support for ML-DSA-65 
and ML-DSA-87, the two post-quantum public key algorithms that the macOS secure enclave supports. The other
Passkey implementations that I have used for testing, iCloud Keychain and 1Password, do not seem to 
support this yet.

You can find the code [here](https://github.com/nresare/idbat) and a downloadable binary
[here](https://github.com/nresare/idbat/releases).
