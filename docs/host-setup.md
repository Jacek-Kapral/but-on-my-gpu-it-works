# Host setup notes

Verified: 2026-12-14

## System
- OS: Ubuntu 26.04.1 LTS (Xubuntu flavour)
- Kernel: 7.0.0-48-generic

## GPU
- Discrete: Sapphire Pulse Radeon RX 9070 XT (Navi 48, gfx1201), 16 GB VRAM
- Integrated: Ryzen iGPU (Raphael, gfx1036), also visible to ROCm
- Driver: inbox amdgpu kernel driver, no DKMS (`dkms status` is empty)

## ROCm
- Version: ROCm Core 7.14 (`/opt/rocm/core-7.14`)
- Source: AMD apt repositories (`amdgpu.list`, `rocm.list`),
  repos configured with the `amdgpu-install` package (31.40.1.26130000)
- Ubuntu archive ROCm (7.1.1) is deliberately NOT installed, to keep a single source
  (see ADR 0001)

## Containers
- Docker: docker-ce 29.10.1 from Docker's apt repository (not snap)
- User groups: video, render, docker

## Access
- Remote access over SSH with key authentication (dedicated key for this host)

## Open items
- Verify GPU visibility inside a container (only gfx1201 should be exposed)
- Check VRAM usage at idle: `rocm-smi --showmeminfo vram`