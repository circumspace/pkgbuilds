# proton-pass-biometrics

Source-built Arch package of [Proton Pass](https://proton.me/pass) desktop
(`ProtonMail/WebClients`, tag `proton-pass@1.46.0`) with Linux fingerprint
unlock added. The fork is carried entirely by two patches on top of the
upstream tarball; nothing else is vendored.

Replaces `proton-pass-bin` (same binary name `proton-pass`, same desktop
entry, bundled Electron — no system `electron` dependency).

## Unlock behavior

The fingerprint prompt unlocks the desktop UI. Proton Pass follows its
[upstream rules for a platform without app-bound key storage](https://github.com/ProtonMail/WebClients/blob/proton-pass%401.46.0/packages/pass/lib/auth/lock/biometrics/adapter.ts).
An online session can use the system prompt. Starting offline requires
your Proton password. Browser extension unlock that requires a stored
secret is unsupported by this backend.

- The Linux backend checks for `/usr/bin/pkcheck` and an enrolled finger
  through fprintd. If the check fails, the settings hide the option unless
  it is already selected.
- The backend keeps a system bus connection open and passes its unique
  name to polkit for the `ch.proton.pass.unlock` action. An active local
  session uses `auth_self`. PAM decides which methods to offer. On Omarchy
  this normally means a fingerprint with the system password as fallback.
- Only a successful authorization unlocks the UI. Dismissing the prompt
  cancels the attempt. Other failures leave the app locked.
- The Linux bridge rejects biometric key reads, writes and deletions.
  GNOME Keyring can share unlocked entries with other programs in the
  user session. It cannot provide the app binding required to persist
  a biometric unlock key.

## Upgrading from a build that stored keys

Check that you can sign in with your password before updating. Once you
resume your session or unlock with your password, Proton Pass can clear
the old biometric envelope from its saved session. The upstream cleanup
may log a warning because the Linux backend rejects key removal.

The update leaves existing Secret Service entries untouched. Older builds
used a local account index that does not identify a unique installation or
collection. Automatically removing matches could delete another profile's
entry. If you need to retire old entries, verify their ownership separately.
The new backend never uses them.

## Layout

```
PKGBUILD
proton-pass.desktop             desktop entry (same as proton-pass-bin)
ch.proton.pass.unlock.policy     polkit action, installed to /usr/share/polkit-1/actions
0001-rust-linux-biometrics-backend.patch
0002-ts-enable-linux-biometrics.patch
```

## Build & install

Use a disposable Arch build environment with Node 24. Transfer the
resulting package to the target system for installation.

```sh
makepkg -sf
sudo pacman -U proton-pass-biometrics-1.46.0-2-x86_64.pkg.tar.zst
```

Every runtime dependency in the `PKGBUILD` is available from Arch's `core` or
`extra` repository. The build dependencies are all in `extra`:

- `nodejs-lts-krypton`: Node 24; upstream requires Node `^26.15.0` (a
  warning, not a hard error — pnpm does not enforce root `engines` during
  install). Node 24 is used because Node ≥25 breaks electron-forge
  packaging (see the Node note below).
- `corepack`: provides the `corepack` command and fetches the upstream-pinned
  pnpm 12.25.1 release.
- `rust`: builds the native modules; upstream declares no minimum Rust version.

No prerequisite package needs an AUR or manual installation. During the build,
pnpm downloads locked JavaScript dependencies from npm, and Cargo downloads
locked crates from crates.io. Runtime fingerprint unlock requires `fprintd`,
`gnome-keyring`, `polkit`, and at least one enrolled finger (`fprintd-enroll`).

Installing the package replaces `proton-pass-bin` through its `conflicts` and
`provides` metadata.

Upstream's `.npmrc` points `@protontech` packages to Proton's Nexus registry,
but all are also available on the public npm registry, including
`@protontech/logger@1.1.0`.

> Node ≥25 must not drive the build: its packaging path exits silently
> inside electron-forge (exit 0, no `out/`). pnpm and forge's child
> processes resolve `node` from PATH, so `mise exec node@24 -- makepkg`
> is NOT sufficient when `/usr/bin/node` is ≥25 — put the Node 24 bin
> directory at the front of PATH explicitly, or install the system
> `nodejs-lts-krypton`. The PKGBUILD's build() guards against a wrong
> `node` before the long install.

## Verification

Run the following from the prepared source tree after installing build
dependencies in the build environment.

```sh
cd applications/pass-desktop
cargo test --locked --manifest-path native/Cargo.toml -p shared biometrics
pnpm exec vitest run src/lib/biometrics/biometrics.linux.spec.ts src/preload.linux.spec.ts
```

For a desktop smoke test, use a test account and a running polkit agent.
Lock the Pass desktop app and check approval, dismissal and denial.
Restart offline and verify that the password prompt appears.
