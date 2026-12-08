# 1. Use Ubuntu 26.04.1 LTS as the host OS

- Status: accepted
- Date: 2026-12-08

## Context

The platform needs a Linux host that runs ROCm for GPU inference (vLLM, with llama.cpp as a fallback) and, later, k3s with GPU access.

Hardware: Ryzen 5 7600X3D, 32 GB RAM, Radeon RX 9070 XT (RDNA4, gfx1201, 16 GB VRAM).

The GPU is the riskiest part of the whole project. RDNA4 is a recent architecture, and ROCm support depends on the combination of kernel, driver, ROCm version and distribution. The OS choice should therefore minimize the number of unknowns around the GPU, not optimize for anything else.

Decision drivers:

1. Official AMD support for this exact GPU on this exact OS.
2. A kernel new enough for RDNA4, delivered by the distribution (no out-of-tree drivers if avoidable).
3. Reproducible installation (it has to be expressible as Ansible later).
4. Amount of existing documentation and community experience.
5. Long-term support, so the host does not need replacing during the project.

## Options considered

- **A. Ubuntu 24.04 LTS** (the conservative default).
- **B. Ubuntu 26.04.1 LTS** (the newest LTS, released April 2026; the .1 point release collects the first post-launch fixes).
- **C. Debian 12/13** (suggested as a lighter alternative).

## Analysis

| Criterion | 24.04 LTS | 26.04.1 LTS |
|---|---|---|
| AMD support for RX 9070 XT | Listed, but only with a newer kernel (HWE or OEM 6.17+) rather than the stock GA 6.8 | Listed with the stock GA 7.0 kernel and the inbox driver |
| Kernel | Needs an opt-in newer kernel for RDNA4 | Newer kernel out of the box |
| ROCm packaging | AMD's own repository / installer | Same, plus ROCm packages in the Ubuntu archive (older version, 7.1 at launch) |
| Documentation and tutorials | More, and mostly written for this release | Less, so more first-hand troubleshooting |
| Known problems found | None specific to the GPU | AMD's out-of-tree `amdgpu-dkms` fails to build on some 7.0.x kernels (avoidable, see below) |
| Standard support window | Until about 2029 | Until about 2031 |

Option C (Debian) was rejected early. The weight difference compared to Ubuntu is a few hundred MB of RAM on a 32 GB machine, which is irrelevant next to the model and the cluster. In AMD's documentation Debian is not listed as supported for consumer Radeon cards, and Debian's stable kernels are older, which matters for RDNA4.

## How the decision was reached

1. **Initial hypothesis: 24.04.** It is the conservative choice, and the AMD documentation pages found first listed 24.04 and did not list 26.04.
2. **That information turned out to be outdated.** The current ROCm compatibility matrix and release notes list Ubuntu 26.04.1 with the GA 7.0 kernel and the inbox kernel driver, and AMD's Radeon Software for Linux 26.12 added official 26.04 support.
3. **The kernel changes the comparison.** For this GPU, 24.04 also needs a newer kernel than its default, so choosing it does not avoid "newness". It only moves the novelty from the distribution to the kernel.
4. **Searched for real-world problems** (bug trackers, vendor forums). Findings:
   - `amdgpu-dkms` fails to build on some 26.04 kernels. The workaround is to install ROCm with `--no-dkms` and use the inbox driver, which is also the path AMD now lists as supported.
   - A user with the same GPU reported GPU hangs that were caused by a leftover `amdgpu.cwsr_enable=0` kernel parameter from an old workaround. Lesson: do not carry over kernel parameters from older posts.
   - Mixing ROCm packages from the Ubuntu archive and from AMD's repository leads to duplicated libraries. Lesson: use one source only.
   - Hangs reported on other RDNA3 cards with nightly ROCm builds on 26.04 are not directly relevant (different card, nightly builds), but they show the kind of instability to expect when using unreleased builds.
5. **Not found:** reports for exactly this combination (RX 9070 XT, stable ROCm, inbox kernel, 26.04). Absence of reports is weak evidence, so the plan below includes a fallback.

## Decision

Use **Ubuntu 26.04.1 LTS** on the host, with:

- the **inbox** `amdgpu` kernel driver (no `amdgpu-dkms`),
- **one** ROCm source, chosen and recorded in `host/` notes (Ubuntu archive or AMD's repository, not both),
- no extra kernel parameters unless a documented problem requires them, and each one recorded with its reason.

## Consequences

- (+) The OS and GPU combination is on AMD's current support list, with a kernel that already supports RDNA4.
- (+) Longer support window; no OS replacement during the project.
- (+) Installation is a clean fit for configuration as code.
- (-) Fewer tutorials and community answers than 24.04; more troubleshooting will be first-hand (documented in `docs/` as it happens).
- (-) The ROCm version in the Ubuntu archive lags behind upstream, so a newer version may need AMD's repository (never both at once).
- (-) Newer kernels sometimes break out-of-tree modules; staying on the inbox driver avoids this.

## Fallback plan

If ROCm does not detect the GPU (`rocminfo`, `rocm-smi`) or inference is unstable after a reasonable time-box (a few evenings), reinstall **24.04.5 with the HWE/OEM kernel** that AMD lists for this GPU, and record the result as ADR `0002`, marking this one as superseded.

Record on every setup: OS release, kernel version, ROCm version and source, firmware package version.

## Review trigger

Revisit if: AMD drops 26.04 from the compatibility matrix, a kernel update breaks the GPU, or a newer ROCm release requires a different kernel/OS combination.

## Sources (checked 2026-12-08)

- ROCm compatibility matrix: https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html
- ROCm release notes: https://rocm.docs.amd.com/en/latest/about/release-notes.html
- Radeon Software for Linux 26.12 release notes: https://www.amd.com/en/resources/support-articles/release-notes/RN-AMDGPU-UNIFIED-LINUX-26-12.html
- ROCm system requirements (Linux): https://rocm.docs.amd.com/projects/install-on-linux/en/latest/reference/system-requirements.html
- Canonical, ROCm in Ubuntu: https://ubuntu.com/blog/amd-rocm-on-ubuntu
- `amdgpu-dkms` build failures: https://github.com/ROCm/ROCm/issues/6193 and https://github.com/ROCm/amdgpu/issues/220
- RX 9070 XT hang caused by a kernel parameter: https://github.com/ROCm/TheRock/issues/9861
