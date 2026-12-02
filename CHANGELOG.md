# Changelog

## v9.5 (2026-11-22)

**New desktop data files are packaged instead of breaking the build.**

- The builder packages new files and symlinks under `/usr/share/` and logs a warning naming each one. Debian lintian metadata is still left out.
- If upstream adds an unknown file outside `/usr/share/`, or a name the builder cannot safely add to the RPM, the build stops before running `rpmbuild`. The error lists the paths to report in an issue.

## v9.4 (2026-11-21)

**Claude Desktop 6.28899.2 builds again, and Fedora 45 is supported.** Build fix by [@sin4ch](https://github.com/sin4ch) in [#12](https://github.com/brendon-codes/claude-desktop-fedora/pull/12).

- Claude Desktop 6.28899.2 ships a new icon, `/usr/share/pixmaps/claude-desktop.png`, and `rpmbuild` stopped with "Installed (but unpackaged) file(s) found". The RPM now packages the icon when the payload has it; older payloads still build.
- Fedora 43 with Xfce (X11) tested by [@antoine79](https://github.com/antoine79) in [#9](https://github.com/brendon-codes/claude-desktop-fedora/pull/9).
- Troubleshooting: a workaround for Ctrl+Alt+Space not working on KDE Plasma Wayland ([#11](https://github.com/brendon-codes/claude-desktop-fedora/issues/11)).

## v9.3 (2026-10-22)

**Your locale no longer matters.** Reported and fixed by [@anilsrml](https://github.com/anilsrml) in [#7](https://github.com/brendon-codes/claude-desktop-fedora/issues/7) and [#8](https://github.com/brendon-codes/claude-desktop-fedora/pull/8).

- On Turkish systems `build-official.sh` stopped with "unexpected Filename in the signed index". Bash matches ranges like `[A-Za-z]` by the locale's sort order, and Turkish puts `i` and `I` outside them. Azerbaijani, Crimean Tatar, Kurdish (Turkey) and Tatar failed the same way.
- In legacy CJK encodings such as EUC-JP, EUC-KR, GB2312 and Big5, `sort` crashed instead.
- The script now runs under `C.UTF-8` whatever your locale is. On Fedora 44 we ran the signed index check under all 891 locales glibc ships: 39 failed before, none fail now. A full build and install under Turkish works too. Messages from the tools it runs, such as `rpmbuild`, are now in English.

## v9.2 (2026-10-21)

**Verified downloads, full desktop integration.** Contributed by [@arcanistzed](https://github.com/arcanistzed) in [#6](https://github.com/brendon-codes/claude-desktop-fedora/pull/6).

- `build-official.sh` now downloads the `.deb` from Anthropic's signed apt repository instead of the `claude.ai` redirect. It checks the `InRelease` signature against Anthropic's release key, which the script pins by fingerprint. It refuses an index past its `Valid-Until` date. It checks the `Packages` index and the `.deb` against the signed SHA256s, and checks that the package version matches the index. The apt repository doesn't need the browser-shaped User-Agent, so that's gone.
- The signature check refuses expired or revoked keys and bad signatures, not just signatures from the wrong key. The index fields are checked before use.
- `--print-latest` verifies the index and prints the newest version without downloading the app.
- The RPM now packages three things the upstream `postinst` copies in at install time: the GNOME Shell search provider, which puts "Ask Claude" in Activities search; the MIME types for `.mcpb`/`.dxt` extensions and `.skill` files; and the `ccd` launcher link, when the build ships it.
- The RPM now also recommends the rest of the `.deb`'s Recommends: `bubblewrap`, `socat`, `openssh-clients`, `pipewire-libs`, and `gjs`, which runs the search provider.

## v9.1 (2026-10-16)

**Faster RPM step.** Started by [@itsnitinr](https://github.com/itsnitinr) in [#5](https://github.com/brendon-codes/claude-desktop-fedora/pull/5).

- The build looked stuck at "building RPM": Fedora's default zstd level 19 on one core took about 4 minutes on the ~530 MB payload. #5 made it multithreaded.
- On top of #5 the payload now uses zstd level 3 on one core. The RPM is built on your machine and installed right away, so the smaller file wasn't worth the wait. Measured on Fedora 43, 44 and rawhide: about 20 seconds instead of about 4 minutes, under 0.7 GB of memory, and it also works on a 2 GB machine, where level 19 on all cores ran out of memory. The RPM is about 46 MB bigger; the installed files are identical.

## v9 (2026-08-29)

**Official Linux build.** New path, `build-official.sh`, contributed by [@sharpandpearl](https://github.com/sharpandpearl) in [#4](https://github.com/brendon-codes/claude-desktop-fedora/pull/4).

- Builds the RPM from Anthropic's official Linux x86_64 `.deb`.
- Payload is unmodified upstream content.
- Claude Code tab works (real `@ant/claude-native` + `node-pty` ELF modules). Cowork works.
- Chromium sandbox stays enabled; `chrome-sandbox` setuid 4755 preserved and verified post-build.
- Debian-only `postinst` behaviour dropped (AppArmor userns profile, apt repo registration).
- README rewritten around the official build.
