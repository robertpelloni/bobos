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

## Added Dec 18, 2026 — layer-4 OS references (Robert's add-all posture)

The candidate set below the line in the section above is now PINNED (the
"not adopted" wording is superseded for seL4, Qubes, Genode, Redox, and
OpenBSD), and the mature-OS set Robert named has been added. Zircon remains
documented-only (no verified GitHub mirror; Fuchsia monorepo on
googlesource) pending a source ruling.

| Path | Source | Pin |
|---|---|---|
| refs/reactos | reactos/reactos | 57f246028d7c0d0c4d31742f81d1becc991ff727 |
| refs/wayland | gitlab.freedesktop.org/wayland/wayland | f2ecaa61a3a82944ae069de5413104ab7ba2109f |
| refs/haiku | haiku/haiku | 7107bccdfa5ffcd428c7c1440f037f64b4824ef3 |
| refs/freebsd | freebsd/freebsd-src | c132e61f7b2ea2f06a648a8e74248b9a70f7ea34 |
| refs/netbsd | NetBSD/src | fc42467f664b4c096d42e1fac9873d5acfed2b5f |
| refs/illumos | illumos/illumos-gate | e0b16f2d4b5deeb2a9f8cc0c56c7fe4944f03844 |
| refs/plan9 | plan9foundation/plan9 | ed1a9c21e3297d7497a48053d33683375c75fbb4 |
| refs/9front | git.9front.org/plan9front/plan9front | c813cfa1981b3566a34b4d614fa5ec2aaee53819 |
| refs/minix | minix3/minix | c569ed7561210f01fc70b3289c63e6e0c0334e14 |
| refs/serenityos | SerenityOS/serenity | 4267a7c547f273752bb27c156243d3ef44325a08 |
| refs/sel4 | seL4/seL4 | 6afa59fbcddffdb7029ab5559c10a0cad5caaa74 |
| refs/qubes-core-admin | QubesOS/qubes-core-admin | fb2b66d8a11b8d11ded97decce978ce9b18c6f28 |
| refs/genode | genodelabs/genode | 0f275e7afaab44e9a45cecd0eac0b88691278477 |
| refs/redox | redox-os/redox | 77ac29949bb38eafed4ba3aeb313ae480a61c7ce |
| refs/openbsd | openbsd/src | f477b7127c5768fdaf4d91e943aff425ae983547 |

Full bobos reference list (20): refs/linux, refs/explorerexedecompiled,
refs/reactos, refs/wayland, refs/haiku, refs/freebsd, refs/netbsd,
refs/illumos, refs/plan9, refs/9front, refs/minix, refs/serenityos,
refs/sel4, refs/qubes-core-admin, refs/genode, refs/redox, refs/openbsd,
layers/btk, layers/blang, layers/bobwm.

## Dec 18, 2026 — Zircon pinned; layers bumped

- **Zircon located and pinned** (Robert's ruling, Dec 18): the standalone
  fuchsia.googlesource.com/zircon repository declares itself obsolete — its
  README states the source moved into Fuchsia's main repository. The live
  Zircon source is the `zircon/` tree of the Fuchsia monorepo, pinned here as
  `refs/zircon` (fuchsia.googlesource.com/fuchsia @ `d5fd1455`, main HEAD
  verified by ls-remote at pin time). A gitlink pins a repo + commit, not a
  subdirectory; the pinned subject is the `zircon/` subtree.
  **SUPERSEDED later on Dec 18 by Robert's refinement ruling — pin a GitHub
  mirror, not canonical googlesource:** `refs/zircon` now points at the
  GitHub mirror Carthigan-Open-Source/fuchsia-zircon-kernel @ `0346684e`
  (unofficial daily mirror of Zircon with docs and history; pushed the same
  day; its tree carries the `zircon/` directory; HEAD verified by ls-remote
  and API read-back at pin time). The googlesource pin above is retained in
  this record as superseded-by-ruling, not silently replaced. (The other
  GitHub candidate, Carthigan-Open-Source/fuchsia-zircon — a mirror of the
  obsolete standalone repo — was not chosen: its mirror-branch HEAD carries
  no source tree.)
- **Layers bumped** in the same pass: `layers/btk` renamed to
  `layers/bobtk` and pointed at robertpelloni/bobtk's current HEAD (the
  Dec 18 merge + rename), `layers/bobwm` and `layers/blang` advanced to
  their current HEADs.

## Dec 19, 2026 — OS-line extension (Robert's word)

Six more OS-line references join the set: **Fuchsia** (the OS itself,
Zircon's parent project — pinned at the canonical googlesource repo),
**GNU Hurd** with **GNU Mach** and **GNU MIG** (Savannah), the
**Unix History Repo** (the TUHS-derived unified history of historic
Unix), and **Darwin's xnu** (Apple's official open-source distribution).
Already present and unchanged: Linux, illumos (the living OpenSolaris
descendant), ReactOS (the open NT-architecture reference — the only NT
line admitted here; no leaked Microsoft sources, ever), and seL4.
