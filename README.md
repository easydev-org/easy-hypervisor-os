# easy-hypervisor-os

**ehyp-native OS images** — the microvm kernels and rootfs disks that easy-hypervisor (`ehyp`) boots
directly (kernel + initrd + ext4 root, no firmware, no installer). These are *our own* purpose-built
images, not published third-party OS distributions; the compatibility matrix for stock OSes lives in
[`easydev-org/easy-hypervisor-os-compat`](https://github.com/easydev-org/easy-hypervisor-os-compat).

* `systems/microvm/<name>/system.toml` — one manifest per microvm image: the rootfs disk artifact
  (plus the shared `microvm-bzImage` / BSD kernels as `[[extra]]`), the `machine = "microvm"` TOML
  (`kernel`, `cmdline`, memory/vcpus/display/network) and the smoke assertion (serial marker).
* `scripts/run_one.py` — pull the artifact from GHCR (resumable), unpack tar/zstd/raw, render the
  TOML, start `ehyp serve`, poll the assertion, collect evidence.
* `scripts/smoke.sh` — `smoke.sh <id>... | --group microvm | --all`.
* `scripts/fetch-ehyp.sh` — resolve/build the `ehyp` binary (default `main`).
* `scripts/pull-artifact.sh` / `scripts/push_artifact.py` / `scripts/mirror_artifacts.py` — GHCR
  artifact helpers.
* `.github/workflows/smoke.yml` — matrix over the microvm images (or one image).

## Layout

```
systems/microvm/<name>/system.toml   38 ehyp-native microvm guests
  - <distro>-minimal                 14 headless minimal guests
                                      (alpine, arch, debian, fedora, freebsd, netbsd, nixos,
                                       opensuse, ubuntu, void, void-musl, unikraft, wamr, wasm)
  - arch-<desktop>-microvm           24 Arch desktop variants (gnome, plasma, xfce, sway, hyprland, ...)
```

## Run locally

```sh
EHYP_BIN=/path/to/ehyp scripts/smoke.sh --group microvm
EHYP_BIN=/path/to/ehyp scripts/smoke.sh microvm/alpine-minimal
```

`WORK` selects the scratch directory (default `mktemp -d`). Each system runs in `$WORK/<id>/`.
