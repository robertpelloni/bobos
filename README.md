# bobos

**bobos — the secure OS.** Name confirmed by Robert, Dec 18, 2026.

## Status — Dec 29, 2026

Layer 4 of BDK, built strictly on the layers below: shell = bobwm (layer 3), toolkit = bobtk (layer 1), systems language = blang (layer 2). The bobfilez OmniShell lineage is this layer's in-house ancestor.

Its reference set covers the OS lines Robert named: Linux, the Fuchsia/Zircon line, GNU Hurd (hurd/gnumach/mig), the historic Unix line (unix-history-repo), Darwin/xnu, illumos (the Solaris line), ReactOS (the NT line), and seL4. Qubes is a representative pin only (qubes-core-admin); a fuller Qubes set awaits Robert's ruling.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the structure below is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), United Beats Technology Company (United Beats LLC). Layer record: the BDK split registry, held by the BDK hub lane.

## Pinned references (27)

| Path | Source | Pin |
|---|---|---|
| layers/blang | https://github.com/robertpelloni/blang.git | c55af2814f3f1d7e956361c68ef7db95296b7918 |
| layers/bobtk | https://github.com/robertpelloni/bobtk.git | dcdef363b64437e955459d40b42e11c867774ae8 |
| layers/bobwm | https://github.com/robertpelloni/bobwm.git | a5116492ebc1c392958b19800642c531d754a154 |
| refs/9front | https://git.9front.org/plan9front/plan9front | c813cfa1981b3566a34b4d614fa5ec2aaee53819 |
| refs/darwin-xnu | https://github.com/apple-oss-distributions/xnu.git | f6217f891ac0bb64f3d375211650a4c1ff8ca1ea |
| refs/explorerexedecompiled | https://github.com/candlestixxx/explorerexedecompiled.git | 6896c2e8f3b7d622a85f00de4b0b669879e37ef2 |
| refs/freebsd | https://github.com/freebsd/freebsd-src.git | c132e61f7b2ea2f06a648a8e74248b9a70f7ea34 |
| refs/fuchsia | https://fuchsia.googlesource.com/fuchsia | 86741c93d0de46062846651246a28aebc392c494 |
| refs/genode | https://github.com/genodelabs/genode.git | 0f275e7afaab44e9a45cecd0eac0b88691278477 |
| refs/gnumach | https://https.git.savannah.gnu.org/git/hurd/gnumach.git | 773836dcad8da884bcb3110f1747e57969bccf17 |
| refs/haiku | https://github.com/haiku/haiku.git | 7107bccdfa5ffcd428c7c1440f037f64b4824ef3 |
| refs/hurd | https://https.git.savannah.gnu.org/git/hurd/hurd.git | 89584f765c699a3f43d93ebb98253c6fa553eea1 |
| refs/illumos | https://github.com/illumos/illumos-gate.git | e0b16f2d4b5deeb2a9f8cc0c56c7fe4944f03844 |
| refs/linux | https://github.com/torvalds/linux.git | 93204efc930bd7e1d6c4ac323e77b7d1bd856023 |
| refs/mig | https://https.git.savannah.gnu.org/git/hurd/mig.git | cb48044b30fcfe10529ecc1129dd68e93ed73835 |
| refs/minix | https://github.com/minix3/minix.git | c569ed7561210f01fc70b3289c63e6e0c0334e14 |
| refs/netbsd | https://github.com/NetBSD/src.git | fc42467f664b4c096d42e1fac9873d5acfed2b5f |
| refs/openbsd | https://github.com/openbsd/src.git | f477b7127c5768fdaf4d91e943aff425ae983547 |
| refs/plan9 | https://github.com/plan9foundation/plan9.git | ed1a9c21e3297d7497a48053d33683375c75fbb4 |
| refs/qubes-core-admin | https://github.com/QubesOS/qubes-core-admin.git | fb2b66d8a11b8d11ded97decce978ce9b18c6f28 |
| refs/reactos | https://github.com/reactos/reactos.git | 57f246028d7c0d0c4d31742f81d1becc991ff727 |
| refs/redox | https://github.com/redox-os/redox.git | 77ac29949bb38eafed4ba3aeb313ae480a61c7ce |
| refs/sel4 | https://github.com/seL4/seL4.git | 6afa59fbcddffdb7029ab5559c10a0cad5caaa74 |
| refs/serenityos | https://github.com/SerenityOS/serenity.git | 4267a7c547f273752bb27c156243d3ef44325a08 |
| refs/unix-history-repo | https://github.com/dspinellis/unix-history-repo.git | d0d404ce50489bf40a96165ff2fa7291194301b1 |
| refs/wayland | https://gitlab.freedesktop.org/wayland/wayland.git | f2ecaa61a3a82944ae069de5413104ab7ba2109f |
| refs/zircon | https://github.com/Carthigan-Open-Source/fuchsia-zircon-kernel.git | 0346684e358f142560ea463e784c1c510ef45d13 |

## Notes

- **Zircon:** the standalone googlesource zircon repo is obsolete; the live source is the Fuchsia monorepo. On Robert's Dec 18, 2026 ruling, the pin is the GitHub mirror Carthigan-Open-Source/fuchsia-zircon-kernel (an unofficial daily mirror) instead of the monorepo. The superseded googlesource pin is recorded in the split registry (§6.3).
- **Hard fence:** ReactOS only for the NT line — no leaked Microsoft sources, ever. The private Explorer corpora never enter any repository (clean-room wall, as in bobwm).
## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
