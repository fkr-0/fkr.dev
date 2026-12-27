Flashberry
===========

[Documentation](https://flashberry.fkr.dev/) · [Source](https://github.com/fkr-0/flashberry)

**Flashberry** is a container-based tool for building, configuring and
flashing Raspberry Pi images.  It uses `mmdebstrap` to bootstrap a
minimal Debian or Raspberry Pi OS root filesystem for your target
architecture, configures it inside a qemu‑powered chroot, and finally
assembles a partitioned disk image that can be flashed to an SD card
or booted in an emulator.  All of this happens inside Docker so the
host stays clean and reproducible.

### Key features

* Cross‑architecture bootstrapping using **mmdebstrap** and
  **qemu-user-static**.  You can build arm64 or armhf images on any
  Linux host.
* Overlay‑driven configuration: drop files into
  `overlays/boot` or `overlays/rootfs` and they will be merged into
  the final image.  Shell hooks under `hooks/` let you run arbitrary
  commands at various stages of the build.
* A declarative YAML configuration file (`flashberry.yml`) captures
  architecture, user accounts, packages, Wi‑Fi settings and more.
* Make targets for all the major steps: bootstrap the rootfs,
  configure it, assemble the image, compress it, flash it and even
  drop into an interactive shell inside the configured rootfs.
* Privileged Docker containers are used for tasks that need direct
  access to loop devices or block devices.  A separate “flasher”
  image is used to safely write the resulting image to an SD card.
* A responsive local **FastAPI + React** control plane covers configuration,
  build history/live logs, profiles, managed overlays/hooks, image artifacts,
  guarded SD-card workflows, and optional target-container cross-builds.

### Web UI

The production WebUI is served by FastAPI and built from `webui/frontend/`
with **pnpm, Vite, React/TypeScript, Mantine, D3, and Biome**. It is designed
as a local operator surface rather than a public Internet service: Compose
publishes it on `127.0.0.1:8080` by default, FastAPI rejects untrusted Host and
cross-origin state-changing browser requests, and build/flash operations retain
the backend's locking, identity, checksum, and exact confirmation guards. The
WebUI can reach the Docker socket, so widening `FLASHBERRY_WEB_BIND` requires an
explicit matching `FLASHBERRY_WEB_ALLOWED_HOSTS` trust decision.

```sh
# Build/lint/test the frontend and run the FastAPI test suite
make webui-check

# Build and run the local Docker-backed control plane on :8080
make webui
```

The UI opens on an operator overview, adapts its navigation and editing surfaces
to mobile widths, tracks unsaved configuration changes, validates YAML through
the FastAPI/Pydantic model before saving, and streams build/flash state using
server-sent events. The build pipeline chart is rendered with D3; Vite/Rolldown
splits the production JavaScript into cacheable React, Mantine, D3, and app
chunks instead of one monolithic bundle.

Optional target-architecture container bundles are configured in the same YAML:

```yaml
container_images:
  enabled: true
  images:
    - name: example-service
      context: containers/example
      dockerfile: Dockerfile
      tag: latest
      platform: auto  # arm64 -> linux/arm64; armhf -> linux/arm/v7
```

These images are built host-side with Docker Buildx (`make cross-images`) and
injected into the target rootfs as inert archives; Flashberry does not try to run
Docker inside the foreign-architecture qemu chroot. Cross-image staging is
single-writer locked and fail-closed: a rebuild invalidates older bundles first,
and `make configure` verifies the current configuration hash, build-context
fingerprints, bundle sizes/checksums, sidecars, and exact staging file set before
copying anything into the target rootfs.

### Boot Wi-Fi recovery miniapp

Flashberry can optionally make a deployed Pi recoverable when it cannot join any
saved Wi-Fi. Enable `wifi_recovery` in `flashberry.yml` (or with the WebUI):

```yaml
wifi_recovery:
  enabled: true
  interface: wlan0
  ap_prefix: lost-raspi
  ap_password: asdfasdf       # change this for deployed devices
  http_port: 80
  https_port: 443
  connect_timeout_seconds: 20
  monitor_interval_seconds: 8
```

When enabled, `make configure` installs NetworkManager, the stdlib-only Python
recovery service, and its systemd unit. The service uses this state machine:

1. If Wi-Fi is already connected, leave it alone. Otherwise rescan and try saved,
   autoconnect-enabled NetworkManager Wi-Fi profiles.
2. If none connect, pre-scan visible networks and create
   `lost-raspi-<UTC timestamp>` (or the configured prefix) as a WPA-PSK access
   point using NetworkManager shared mode and the configured recovery password.
3. Serve the miniapp on HTTP port 80 and HTTPS port 443. NetworkManager shared
   mode normally makes the Pi the AP gateway at `10.42.0.1`, so a connected phone
   or laptop should open `http://10.42.0.1/` (or the gateway address it received).
   The client device's own `localhost` is **not** the Pi.
4. The miniapp displays the pre-scanned/cached network list and accepts a chosen
   SSID and password. The 202 response is flushed before the radio transition;
   then the AP is torn down and the Pi attempts the submitted network.
5. On success, the NetworkManager profile is persisted and enabled for future
   autoconnect. On failure, the submitted profile is kept with autoconnect
   disabled and a newly timestamped recovery AP is opened again.
6. While online the service continues to watch the link; if Wi-Fi disappears it
   retries saved profiles before re-entering recovery mode.

A single Pi WLAN interface cannot reliably perform a disruptive active scan while
simultaneously acting as an AP on every driver. Flashberry therefore does the
active scan immediately before AP activation and uses NetworkManager's cached BSS
list while the recovery AP is serving clients. HTTPS uses Python's standard
`ssl` module and a locally generated self-signed certificate; browsers will show
the expected trust warning unless that certificate is explicitly trusted. The
Python service itself has no third-party Python dependencies. The target system
packages installed only for this opt-in path are NetworkManager, its shared-mode
support, Python 3, and OpenSSL.

Run its standalone unit + real HTTP/HTTPS state-machine E2E suite with:

```sh
make wifi-recovery-check
```

### Getting started

1. Install Docker on a Linux host and ensure that you can run
   privileged containers.  For cross‑architecture builds you must
   install the binfmt handlers once on the host:

   ```sh
   docker run --privileged --rm tonistiigi/binfmt --install all
   ```

2. Copy `flashberry.yml` to an ignored private file and populate it with your
   desired settings:

   ```sh
   cp flashberry.yml flashberry.local.yml
   $EDITOR flashberry.local.yml
   ```

3. Validate the configuration, then run the build pipeline using the provided Makefile. Typical
   targets are:

   * `make check CFG=flashberry.local.yml` – validate scripts, Compose, tests,
     and configuration safety.
   * `make prepare` – enable binfmt inside the assembler image.
   * `make rootfs` – bootstrap the root filesystem with mmdebstrap.
   * `make configure` – apply your configuration and install
     packages in a qemu‑chroot.
   * `make shell` – optional: enter a shell inside the configured
     rootfs to inspect or tweak it before image assembly.
   * `make image` – assemble the bootable image with a boot
     partition and root partition.
   * `make compress` – compress the image with `zstd` and emit a
     checksum.
   * `make all CFG=flashberry.local.yml` – execute the complete validated build.
   * `make flash DEV=/dev/sdX` – verify and write the newest raw or compressed
     image to an unmounted whole-disk SD-card device (Linux hosts only).

### Example configuration (`flashberry.yml`)

```yaml
# Architecture and base suite
arch: arm64
suite: bookworm
mirror: https://deb.debian.org/debian

# System identity
hostname: flashpi
timezone: Europe/Berlin
locale: en_US.UTF-8

# User and authentication
user:
  name: pi
  password: disabled  # disable password login; use SSH keys only
ssh_authorized_keys: []

# Packages to install inside the chroot
packages:
  - vim
  - htop
  - net-tools
  - openssh-server

# Wi‑Fi configuration (optional; keep real credentials out of Git)
wifi: null

# Optional lost-network recovery portal. Disabled by default.
wifi_recovery:
  enabled: false
  interface: wlan0
  ap_prefix: lost-raspi
  ap_password: asdfasdf
  http_port: 80
  https_port: 443
  connect_timeout_seconds: 20
  monitor_interval_seconds: 8

# Expand the root filesystem on first boot
firstboot_expand_root: true

# Output image size (GB)
image:
  name: flashberry
  size_gb: 4
```

### Interactive shell after configuration

Sometimes you want to inspect or further tweak the root filesystem
before assembling the disk image.  Flashberry provides a `make shell`
target for this purpose.  After running `make configure`, simply run

```sh
make shell
```

This mounts the appropriate pseudo‑filesystems, uses the configured qemu
binfmt, and drops you into a chroot inside the configured rootfs.
Exit the shell (`Ctrl+D`) when you are done.  The subsequent
`make image` will pick up your changes.

### Release and hardware validation

Run `make release-check` before committing a release. This verifies source and
release metadata, but a physical Raspberry Pi boot remains mandatory because
firmware and kernel compatibility varies by board revision. See
`docs/RELEASING.md` for the full process.

The complete user and contributor documentation is published at
<https://flashberry.fkr.dev/>. Build it locally with:

```sh
python -m pip install -r requirements-docs.txt
mkdocs build --strict
```

### Emulation limitations

QEMU's Raspberry Pi machine support varies by QEMU version and does not model
every board or firmware combination. Check the locally supported machines with
`qemu-system-aarch64 -machine help`; a generic `virt` machine cannot directly
boot a Raspberry Pi firmware image. Emulation can assist debugging, but it does
not replace the physical-board release smoke test.
