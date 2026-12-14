# 2. Run inference in containers; the host provides only the kernel driver

- Status: accepted
- Date: 2026-12-14

## Context

The platform needs an inference server (vLLM, with llama.cpp as a fallback) running on an RDNA4 GPU under ROCm. The host runs Ubuntu 26.04.1 LTS with the inbox `amdgpu` driver and ROCm Core 7.14 installed from AMD's apt repositories (see ADR 0001 and `docs/host-setup.md`).

The host has **two** AMD GPUs that ROCm can see:

| PCI address | Device | ROCm target | Render node (at check time) |
|---|---|---|---|
| 0000:03:00.0 | Radeon RX 9070 XT (Navi 48) | gfx1201 | renderD128 |
| 0000:13:00.0 | Ryzen integrated GPU (Raphael) | gfx1036 | renderD129 |

Only the discrete GPU should run inference. The integrated GPU is not a target for model serving, and a workload that picks it by accident would fail in confusing ways.

Decision drivers:

1. Reproducibility: pinned versions, everything expressible as code.
2. Keeping the host clean, so a broken inference stack never breaks the OS.
3. Being able to swap the engine (vLLM to llama.cpp) without touching the host.
4. Deterministic GPU selection on a machine with two GPUs.
5. A path that carries over to k3s in Phase 2.

## Options considered

- **A. Install the inference stack directly on the host** (Python environments, ROCm libraries, vLLM). Simple at first, but mixes application dependencies with the OS and ties the stack to the host's ROCm version.
- **B. Run inference in Docker containers**, passing GPU devices through. The host provides the kernel driver and the device files, the image provides the ROCm userspace and the engine.
- **C. Go straight to k3s.** Final target, but it adds a cluster and a device plugin on top of an unproven GPU setup. Rejected for Phase 1, since debugging two new layers at once hides the cause of problems.

## Decision

Option **B**. Inference runs in containers, and the host provides only the kernel driver and device nodes (host ROCm tools stay installed for diagnostics, not as a runtime dependency).

GPU access rules:

- Pass `/dev/kfd` (the compute interface, shared by all GPUs) and **only the render node of the discrete GPU**, not the whole `/dev/dri` directory. Passing the whole directory would expose both GPUs.
- Identify the render node by **PCI address**, not by number. Render node numbers are assigned by the kernel in detection order and may change after hardware or kernel changes. The mapping is verified with:
  - `lspci | grep VGA` (PCI address to device),
  - `ls -l /dev/dri/by-path/ | grep render` (PCI address to render node),
  - `grep PCI_SLOT_NAME /sys/class/drm/renderD*/device/uevent` (independent confirmation).
- Add the container to the `video` and `render` groups (`render` by numeric GID), because the device files are group-protected.

## Evidence

Test run on 2026-12-14, with the container started as follows (only the discrete GPU's render node passed):

```
docker run --rm --device /dev/kfd --device /dev/dri/renderD128 \
  --group-add video --group-add <render GID> \
  --security-opt seccomp=unconfined \
  rocm/dev-ubuntu-24.04:7.1.1-complete rocminfo
```

Result: `rocminfo` inside the container listed only `gfx1201` (plus its generic target `gfx12-generic`) and no `gfx1036`. This confirms that the isolation works at device level, not only through library settings.

The image ships ROCm 7.1.1 userspace while the host has ROCm Core 7.14, and the GPU was still detected. This indicates that the host's ROCm version matters little for containerized workloads, which lowers the risk from the host OS choice. Only GPU detection was tested so far, not a full inference workload.

## Consequences

- (+) Pinned image tags make the inference environment reproducible and easy to roll back.
- (+) Switching the engine (vLLM to llama.cpp) means switching the image, not reinstalling host packages.
- (+) The integrated GPU is physically unavailable to the container, so it cannot be selected by mistake.
- (+) The same images and device-access model carry over to k3s in Phase 2, where a device plugin replaces the manual `--device` flags.
- (-) Extra layer to maintain: image sizes (multi-GB), pulls, and tag management.
- (-) Security: AMD's documentation lists `--security-opt seccomp=unconfined`, which weakens container isolation, and membership in the `docker` group is effectively root on the host. Acceptable on a private home network. It is not verified whether `seccomp=unconfined` is strictly required here, so this should be tested and removed if possible.
- (-) Render node numbers can change, so scripts must resolve them from the PCI address instead of hard-coding `renderD128`.

## Open questions

- Does Docker accept the stable symlink `/dev/dri/by-path/pci-0000:03:00.0-render` in `--device`, or does it need to be resolved first (`readlink -f`)?
- Is `seccomp=unconfined` needed at all for inference workloads?
- Idle VRAM use of the desktop session: if significant, connect the monitor to the motherboard output so the iGPU drives the display and the whole 16 GB stays available to the model.

## Review trigger

Revisit if: a container cannot reach acceptable performance compared with a host install, the k3s device plugin needs a different access model, or hardware changes alter the GPU layout.

## Sources (checked 2026-12-14)

- Running ROCm Docker containers: https://rocm.docs.amd.com/projects/install-on-linux/en/docs-7.2.2/how-to/docker.html
- ROCm Docker deployment guide: https://rocm.docs.amd.com/en/latest/deploy/docker.html
