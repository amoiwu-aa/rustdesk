# AGENTS.md

## Cursor Cloud specific instructions

RustDesk is a Rust remote-desktop app (Rust core in `src/` + `libs/`) with two GUIs: the
default/legacy **Sciter** UI (built by plain `cargo build`) and the modern **Flutter** UI
(`--features flutter`, much heavier to set up). This environment is set up for the **Sciter /
Rust-core** path, which is what CI builds and tests (see `.github/workflows/ci.yml`). Standard
commands live in `README.md` and `CLAUDE.md`; only the non-obvious caveats are below.

### Environment already provisioned (persisted in the VM snapshot)
- System build/GUI/codec dev libraries via `apt` (GTK, XCB, GStreamer, PulseAudio, PAM, etc.,
  per `.github/workflows/ci.yml`), plus `libstdc++-14-dev` and `xdotool`.
- `vcpkg` at `~/vcpkg` pinned to commit `120deac3062162151622ca4860575a33844ba10b`, with
  `libvpx libyuv opus aom` already installed (using the repo overlay ports in `res/vcpkg`).
- `VCPKG_ROOT=$HOME/vcpkg` is exported from `~/.bashrc` (required for every `cargo build`).

### Non-obvious gotchas
- **`VCPKG_ROOT` must be set** or the build fails to find libvpx/libyuv/opus/aom. It is in
  `~/.bashrc`; if you spawn a non-login shell, export it manually.
- **Default `cc`/`c++` are clang**, and clang needs `libstdc++-14-dev` (not just the -13 dev
  package) to link `-lstdc++`. This is already installed; if you hit `cannot find -lstdc++`,
  reinstall `libstdc++-14-dev`.
- **Default features do NOT need ffmpeg.** `hwcodec` (which pulls the very heavy vcpkg `ffmpeg`
  build) is off by default, so only the four codec libs above are required for `cargo build`.
- **Running the Sciter GUI needs `target/debug/libsciter-gtk.so`.** It is not in git and is
  removed by `cargo clean`. Re-fetch with:
  `wget -q https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.lnx/x64/libsciter-gtk.so -O target/debug/libsciter-gtk.so`
- **A GUI display is available at `DISPLAY=:1`.** Launch the app with
  `DISPLAY=:1 ./target/debug/rustdesk`. The public RustDesk rendezvous network is not reachable
  from this VM (egress restricted), so the ID shows "Generating..." and the status bar says
  "Connecting to the RustDesk network..." — this is expected and does not indicate a build/run
  problem. Local features (settings, permanent password, UI) work offline.

### Common commands
- Build (Rust core / Sciter): `cargo build --locked`  (needs `VCPKG_ROOT`)
- Test (matches CI): `cargo test --locked --workspace --no-fail-fast -- --skip test_get_cursor_pos --skip test_get_key_state`
- Run GUI: `DISPLAY=:1 ./target/debug/rustdesk`
- Flutter UI (heavier; not set up here): see `flutter/run.sh` — needs Flutter SDK 3.24.5,
  `flutter_rust_bridge_codegen` 1.80.1, and the vcpkg `ffmpeg` port.
