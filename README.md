# nobara-rdna2-resume-fix
Nobara Linux 7.3.10 experimental kernel addressing AMD RDNA2 suspend/resume and DPMS failures by reverting commit d7a7d21bebae.

## How this project came to life

I have no programming experience. This project was born out of necessity and frustration with persistent power management failures in Nobara.

Every kernel released after 7.3.4 caused problems on my system. Meanwhile, Nobara's automatic kernel retention mechanism was progressively removing older, functioning kernels. With only one reliably functioning kernel remaining, I was facing the prospect of eventually being left without a usable computer because the underlying regression remained unresolved.

Rather than waiting indefinitely for a solution, I decided to investigate how difficult the problem actually was to identify and resolve. This also became an experiment to evaluate the capabilities of OpenAI's GPT-6.2 Instant model, without spending additional money on advanced reasoning or specialised coding tools.

Through an ordinary conversation, ChatGPT guided me through system diagnostics, kernel source code comparisons, identifying a suspected regression, reverting the relevant commit, compiling a modified Linux kernel and installing it alongside my existing kernel.

My contribution was simply to follow the instructions, execute the terminal commands and report the results. The modified kernel successfully passed both initial suspend/resume and display power management tests.

This experience raises an important question about the priorities of modern Linux distributions. Gaming performance and new features are welcome, but fundamental functionality, reliability and stability should come first. Users should never be forced into a situation where functioning kernels are progressively removed while their replacements contain unresolved regressions.

At this rate, I might eventually create my own Linux distribution — one dedicated to the rather ambitious goal of simply having a computer that works.

I say this partly in jest, but if AI continues to make advanced software development accessible to people without programming experience, I would genuinely consider pursuing such a project in the future.

I am sharing this work freely because I believe knowledge and technological progress should benefit everyone.

My sincere appreciation goes to the engineers, researchers and developers at OpenAI. Their work is breaking down technical barriers that previously prevented ordinary people from solving complex problems independently. That is an extraordinary contribution to humanity.


## Technical background

Kernel 7.3.4 was the last reliably functioning kernel on my system. Starting with kernel 7.3.5, recurring power management recovery failures occurred.

The investigation identified the following suspected regression:

- Commit: [d7a7d21bebae](https://github.com/CachyOS/linux/commit/d7a7d21bebae)
- Subject: drm/amdgpu: clear RB_OVERFLOW bit when enabling interrupts for navi10_ih
- Source file: `drivers/gpu/drm/amd/amdgpu/navi10_ih.c`

This commit was reverted while retaining the existing Nobara patches.

## Hardware and environment

| Component | Specification |
|---|---|
| Distribution | Nobara Linux 44 |
| Desktop | KDE Plasma / Wayland |
| CPU | AMD Ryzen 5 5600X |
| GPU | AMD Radeon RDNA2 / Navi 22 |
| GPU PCI ID | 1002:73df |
| GPU subsystem | 148c:2410 |
| Motherboard | MSI MAG B550 TOMAHAWK MAX WIFI |
| RAM | 32 GB |
| Suspend mode | S3 (deep) |
| Secure Boot | Disabled |

## Test results

| Kernel | Result |
|---|---|
| Nobara 7.3.4 | Suspend/resume working |
| Nobara 7.3.5–7.3.10 | Recurring power management recovery failures |
| Modified Nobara 7.3.10 | Initial S3 and DPMS tests successful |

The modified kernel successfully recovered from both manually triggered S3 suspend and DPMS display power-off.

## Modified kernel

`7.3.10-200.nobara.fc44.ih-revert.x86_64`

Build information:

- CachyOS kernel tag: `cachyos-7.3.10-1`
- Nobara RPM sources revision: `86babea36109`
- Standard Nobara kernel configuration, non-EAC variant
- Compilation time: 36 minutes and 29 seconds
- Compiled on an AMD Ryzen 5 5600X

## Downloads

The compiled kernel, modules, corresponding source code, checksums and installation instructions will be made available through GitHub Releases.

## Current status

The modified kernel is installed and running on my personal computer.

Both initial power management tests were successful. The identified commit is a strong regression candidate, although a controlled comparison using identically built kernels has not been performed.

Further technical validation is left to the Nobara, CachyOS and Linux kernel developers.

## License

Linux kernel code is distributed under GPL-2.0-only, with applicable per-file licensing and exceptions retained.
