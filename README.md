# Claude Desktop for Fedora 44

This repository is a fork of [dewzor/claude-desktop-fedora](https://github.com/dewzor/claude-desktop-fedora).

Install **Claude Desktop on Fedora 44** as a native RPM, built from Anthropic's **official Linux x86_64 build**. Unmodified upstream payload, Chromium sandbox on, Claude Code and Cowork working. Tested on Fedora 44 with KDE Plasma (Wayland) and GNOME (Wayland), on Fedora 43 with Xfce (X11), and builds and installs on Fedora 45.

**TL;DR:** `./build-official.sh && sudo dnf install build/official/claude-desktop-*.rpm`

> Unofficial packaging. Anthropic ships the app; this repo only rewraps it for `dnf`. If you hit a packaging bug, open an issue here, not with Anthropic.

## Install Claude Desktop on Fedora 44

```bash
sudo dnf install rpm-build binutils file xz curl gnupg2

git clone https://github.com/brendon-codes/claude-desktop-fedora.git
cd claude-desktop-fedora
./build-official.sh
sudo dnf install build/official/claude-desktop-*.rpm
```

Launch **Claude** from your application menu, or run `claude-desktop`. The launcher also ships two desktop actions: *New Chat* and *New Claude Code Session*.

The build runs entirely as your own user; root is only needed for the final `dnf install`.

## What works on Fedora 44

| Feature | Status |
| --- | --- |
| Fedora 44, KDE Plasma (Wayland) | Tested |
| Fedora 44, GNOME (Wayland) | Tested |
| Fedora 43, Xfce (X11) | Tested |
| Fedora 45 | Builds and installs |
| Claude Code tab (integrated terminal) | Working |
| Cowork | Working |
| MCP (Model Context Protocol) | Working |
| Chrome extension MCP bridge | Working |
| Native window frame | Yes, no patching needed |
| Chromium sandbox | Enabled (`chrome-sandbox` setuid 4755, no `--no-sandbox`) |
| System tray | Working |
| GNOME Activities search ("Ask Claude") | Working |
| Open `.mcpb`, `.dxt` and `.skill` files in Claude | Working |
| Auto-download latest Claude | Yes, from Anthropic's signed apt repository |
| Architecture | x86_64 only (see FAQ) |

## How the Fedora RPM is built

Anthropic publishes an official Linux build of Claude Desktop, but only as a `.deb`. The payload inside is ordinary, self-contained Linux content under `/usr/lib/claude-desktop`. Nothing in it is Debian-specific except the wrapper and dependency names.

`build-official.sh`:

1. Fetches the `InRelease` index of Anthropic's apt repository and checks its signature against Anthropic's release key. The script pins the key by fingerprint, `31DD DE24 DDFA B679 F42D 7BD2 BAA9 29FF 1A7E CACE`, the one in the Claude Code setup docs. It refuses an index past its `Valid-Until` date, so an old index can't be replayed once it expires (as long as the system clock is right)
2. Checks the `Packages` index against the SHA256 in the signed index and picks the newest `claude-desktop` entry
3. Downloads that `.deb`, about 175 MB, and checks it against the SHA256 in the signed index
4. Unpacks it and checks that the control file's version matches the signed index
5. Verifies that `@ant/claude-native` and `node-pty` are real ELF x86-64 objects, and fails loudly if not
6. Maps the Debian dependencies to Fedora package names
7. Adds new files and symlinks under `/usr/share/` to the package and warns about each one. It skips Debian lintian metadata and stops on unknown files elsewhere or names it cannot safely add.
8. Builds an RPM with `rpmbuild`, preserving `chrome-sandbox` setuid via `%attr(4755,root,root)`
9. Confirms the setuid bit survived into the package metadata

The payload is **unmodified upstream content**.

At install time the upstream `postinst` also copies three things out of `resources/`. It has to, because electron-installer-debian, which builds the `.deb`, can't ship extra files. The RPM packages them as ordinary files, so `dnf remove` cleans them up:

- the GNOME Shell search provider, `com.anthropic.Claude.search-provider.ini` plus its D-Bus service, which adds an "Ask Claude" result to Activities search
- the MIME types for `.mcpb`/`.dxt` desktop extensions and `.skill` files, so they open in Claude
- the `/usr/bin/ccd` launcher link, when the build ships `resources/bin/ccd`

Two Debian-specific `postinst` behaviours are intentionally dropped:

- The AppArmor `flags=(unconfined)` userns profile. That one is only needed on Ubuntu 24.04+, which restricts unprivileged user namespaces. Fedora leaves them enabled.
- apt repository registration.

### Options

```
--deb PATH     Use an already-downloaded .deb instead of fetching it. Skips verification.
--outdir DIR   Where to write the finished RPM (default: ./build/official).
--release N    RPM release field (default: 1).
--keep         Keep the build tree for inspection.
--print-latest Verify the signed index, print "VERSION SHA256 FILENAME" for the
               newest build, and exit without downloading it.
```

## Updating Claude Desktop on Fedora

The RPM does not auto-update. To pick up a new release:

```bash
./build-official.sh
sudo dnf install build/official/claude-desktop-*.rpm
```

The spec carries `Obsoletes: claude-desktop < %{version}-%{release}`, so a newer build cleanly replaces any earlier locally-built package.

## MCP setup on Fedora

MCP servers are configured at:

```
~/.config/Claude/claude_desktop_config.json
```

Same format as macOS and Windows Claude Desktop. Drop in your `mcpServers` block and restart the app.

Logs live in `~/.config/Claude/logs/` (`main.log`, `mcp.log`, `ssh.log`, …).

## Troubleshooting on Fedora 44

Exact error strings and what they mean.

### `InRelease is not signed by Anthropic's release key` / `signature check failed`
The apt index didn't verify against the pinned key, or it was signed with an expired or revoked key. Don't work around this with `--deb`. Check https://code.claude.com/docs/en/desktop-linux and the key at https://downloads.claude.ai/claude-desktop/key.asc for a key change, and open an issue.

### `cannot package these upstream files`
The payload contains a file the script cannot package safely: one outside the places it is
allowed to add files, or a name that cannot go in the RPM file list. Include the listed
paths when you [open an issue](https://github.com/brendon-codes/claude-desktop-fedora/issues).

### `the signed index expired`
The index is past its `Valid-Until` date, which Anthropic sets a week after signing it. Either the repository hasn't been re-signed in that time, or your system clock is wrong. Check the clock first.

### `'--ozone-platform=wayland' is not compatible with Vulkan`
Chromium noise on Wayland sessions. Cosmetic; ignore.

### Cowork says the VM sandbox is unavailable
Install the optional VM stack: `sudo dnf install qemu-system-x86 edk2-ovmf virtiofsd`. The RPM lists these as `Suggests:`.

### Ctrl+Alt+Space does nothing on KDE Plasma (Wayland)
Seen with 5.1231.x and later. The Chromium inside the app sees the shortcut KDE saved on an earlier run and skips registering it again, so KDE leaves it switched off. Chromium fixed this in October 2026; the fix should reach Claude Desktop once it moves to Electron 46. Until then, clear KDE's stale entry and start Claude:

```bash
qdbus-qt6 org.kde.kglobalaccel /component/com_anthropic_Claude org.kde.kglobalaccel.Component.cleanUp
```

KDE saves the entry again, so it can come back on the next launch. Running the command before each start keeps it working; this also resets the key to Ctrl+Alt+Space if you changed it in KDE settings. Details and a wrapper in [#11](https://github.com/brendon-codes/claude-desktop-fedora/issues/11).

### Package conflicts with `claude-desktop-unofficial`
That's [aaddrick/claude-desktop-debian](https://github.com/aaddrick/claude-desktop-debian)'s RPM, which adds a launcher wrapper and a `--doctor`. Both packages share `~/.config/Claude`, so run one or the other, not both.

## FAQ

### Does Claude Desktop work on Fedora 44?
Yes, tested on Fedora 44 with KDE Plasma (Wayland) and GNOME (Wayland).

### Does it work on Fedora 43 or older?
Fedora 43 works: tested with Xfce (X11) on build 3.6556.2. The build, the install and the Claude Code tab work unchanged. On Xfce the main window has no window manager frame, because the app draws its own title bar.

Older releases are untested. The payload is self-contained (bundled Electron), so the only real constraint is the runtime dependency list. If you try it, open an issue with what you see.

### Does the Claude Code tab work?
Yes. That's the whole point of the official-build path. Look for `[CCD] Initialized` in `~/.config/Claude/logs/main.log`.

### Does Cowork work?
Yes. Cowork's optional full-VM sandbox needs `qemu-system-x86`, `edk2-ovmf` and `virtiofsd`; they're listed as `Suggests:` in the RPM and are harmless to omit.

### Does MCP work?
Yes. Config lives at `~/.config/Claude/claude_desktop_config.json`.

### Why x86_64 only?
The script only builds for x86_64 for now. An `arm64` build exists in Anthropic's apt repo; if you need it, fetch that `.deb` yourself and pass it in with `--deb PATH` (the script currently refuses non-x86_64 hosts, patches welcome).

### I see a Wayland/Vulkan warning in the logs
`'--ozone-platform=wayland' is not compatible with Vulkan` is Chromium noise. It's cosmetic.

### How do I uninstall Claude Desktop from Fedora?
```bash
sudo dnf remove claude-desktop
```

## Credits

- [@bsneed](https://github.com/bsneed) (Brandon Sneed): the original project this one grew out of.
- [@anilsrml](https://github.com/anilsrml) (Anıl Sürmeli): found and fixed the locale bug that broke builds on Turkish and other systems ([#8](https://github.com/brendon-codes/claude-desktop-fedora/pull/8)).
- [@arcanistzed](https://github.com/arcanistzed): download verification against Anthropic's signed apt repo, GNOME search and file associations ([#6](https://github.com/brendon-codes/claude-desktop-fedora/pull/6)).
- [@itsnitinr](https://github.com/itsnitinr): multithreaded zstd payload compression ([#5](https://github.com/brendon-codes/claude-desktop-fedora/pull/5)).
- [@sharpandpearl](https://github.com/sharpandpearl): `build-official.sh` ([#4](https://github.com/brendon-codes/claude-desktop-fedora/pull/4)).
- [@gordonmessmer](https://github.com/gordonmessmer): the [com.anthropic.Claude](https://github.com/gordonmessmer/com.anthropic.Claude) Flatpak manifest that our earlier Flatpak was based on.

## License

Dual-licensed under MIT and Apache 2.0. See [LICENSE-MIT](LICENSE-MIT) and [LICENSE-APACHE](LICENSE-APACHE).

The Claude Desktop application is not included in this repository and is covered by [Anthropic's Consumer Terms](https://www.anthropic.com/legal/consumer-terms).
