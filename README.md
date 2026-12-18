# bobos

**bobos — the secure OS.** (Working name, Robert-vetoable.)

Status: **STAGING (2026-12-18)** — repository created and the in-program
references pinned under Robert's Dec 18, 2026 direction. The wider OS/kernel
candidate set is staged for Robert's ruling (below), NOT adopted. No OS
merging has been done.

Layer 4 of the BTK full-stack program (registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §6.3). bobos combines OS
and kernel work into a secure OS built strictly on the layers below:

- **Shell:** bobwm (layer 3)
- **Toolkit:** btk/bobui (layer 1)
- **Systems language:** blang (layer 2)

The bobfilez OmniShell lineage is the in-house ancestor of this layer.

## Pinned references

| Path | Source | Pin |
|---|---|---|
| refs/linux | torvalds/linux | 93204efc930bd7e1d6c4ac323e77b7d1bd856023 |
| refs/explorerexedecompiled | candlestixxx/explorerexedecompiled | 6896c2e8f3b7d622a85f00de4b0b669879e37ef2 |
| layers/btk | robertpelloni/btk | f0a92ba6c40c5ba43881e9dbb3436de5a6f4d513 |
| layers/blang | robertpelloni/blang | 63b9de0ea2674d21e10800b27d5dc1c4a2ba9335 |
| layers/bobwm | robertpelloni/bobwm | bc221d67203e16ee789bf635df0806dda59853f2 |

`refs/explorerexedecompiled` represents the Windows/explorer line. The
private Explorer 19045 corpus itself never enters any repository —
clean-room wall: only behavioural specifications and function-map-derived
tests may cross.

## Candidate reference set — FOR ROBERT'S RULING (not adopted, not pinned)

- **seL4** — formally verified microkernel (seL4/seL4)
- **Qubes OS** — isolation architecture (multi-repo project; representative:
  QubesOS/qubes-core-admin)
- **Genode** — component OS framework (genodelabs/genode)
- **Redox** — Rust microkernel OS (redox-os/redox)
- **OpenBSD** — security-focused BSD (openbsd/src)
- **Zircon** — Fuchsia's kernel; lives in the Fuchsia monorepo on
  googlesource, no GitHub mirror verified 2026-12-18 — needs a source ruling
  before it can be staged as a submodule.
