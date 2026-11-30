# Working on RoamRun

Guidance for agents changing this repository. (To *use* RoamRun from an agent,
see `skills/roamrun/SKILL.md` — installed with `roamrun init` or
`npx skills add mh-mobile/RoamRun`.)

## Build & run

- `make app` builds `RoamRun.app` (menu bar app and `roamrun` CLI in one binary);
  `make run` also launches it. Don't call `swift build` directly — `make` pins
  Xcode's toolchain and stamps the real SDK version (needed for Liquid Glass).
  It builds device control's Rust library first (`Rust/RoamRunDevice`), with the
  Rust its `rust-toolchain.toml` names (rustup fetches it); `CARGO=` picks another.
  After changing `Cargo.lock`: `make licenses`, and commit the file it writes; and `make audit`
  (CI runs it too, and every Monday): an advisory against a crate it pins is either a reason
  to change the crate or, looked into, a line in `scripts/audit-crates.py` saying why not.
- `make format` runs SwiftFormat over the Swift sources: line breaks, indentation and spaces (the
  Makefile pins its version, `.swiftformat` lists its rules). Run it before a commit; CI doesn't check it.
- Device control keeps a key and a list (which devices are switched on) in the
  Keychain, which asks about a build signed ad hoc after every rebuild. `make app` signs with an Apple Development certificate
  when the keychain holds one (else ad hoc); `SIGN_ID=` picks another.
- `make install-cli` links `/usr/local/bin/roamrun` to the build in the repo
  folder (for development; the app's first screen / Settings link the copy that
  is running, e.g. `/Applications`). `make dmg` packages.
- `iOS/` is RoamRun Introducer, the app with which a device introduces a far Mac itself. It isn't
  part of `make app`: `cd iOS && xcodegen generate`, then Xcode (set a team). Its engine runs on a
  Mac under a test service type — the command is at the top of `iOS/Checks/relay-check.swift` — and
  it compiles the Mac's `Sources/RoamRun/Pairing/IntroductionLines.swift` (the line formats; keep it
  Foundation only). The code's short names are written on both sides: `codeURL` on the Mac,
  `Session.open` in the app — change both.
- `Rust/roamrunctl/` is `pair introduce` for a machine that has no RoamRun (its own crate and
  `Cargo.lock`; not part of `make app`): `cargo build --locked && cargo test` there (CI also runs
  `cargo clippy --locked --all-targets -- -D warnings`, in both crates), and
  `scripts/local-check.py` for the mechanics on this Mac. Its version is RoamRun's (its `build.rs`
  reads `Info.plist`). `make audit` covers its lock too, and `make licenses` writes its
  `THIRD-PARTY-LICENSES.txt`, which its archives carry: both after changing its `Cargo.lock`.
- `make page-check` runs `view`'s page (`Rust/roamrunctl/src/view.html`) in a headless Chromium against a made-up
  server and decoder (`scripts/page-check.cjs`; Node 20 or later, Playwright pinned in `scripts/page-check.sh`).
  CI runs it too. A change to the page's behaviour takes a check there.
- CI doesn't run for a change of Markdown files or `docs/` alone, except the READMEs,
  the docs that `DocumentTests` lists and the skills: `make test` checks their `roamrun …` commands, and
  the skills ship. A new document that gives `roamrun` commands to run goes in that list and in `ci.yml`'s `paths`.
- `make test` runs the unit tests (log parsing, port attribution, status-file
  ownership, names). They never touch the real status/profile files or start a
  real bridge — keep it that way (no `AppCoordinator` in tests). A bridge on a
  fully faked `BridgeEnv` is fine: it only opens relays on 127.0.0.1.
- Only one RoamRun app runs at a time (matched by bundle id): a dev build won't
  start while an installed copy is running — quit that one first.
- UI screenshots without screen-recording rights: build with `make app SNAPSHOT=1`
  (dev only — rebuild with plain `make app` afterwards), then
  `MB_SNAPSHOT=/tmp/x.png [MB_SNAPSHOT_SHEET=add|settings] [MB_APPEARANCE=dark] RoamRun.app/Contents/MacOS/RoamRun`
  (Liquid Glass surfaces and the main window's sidebar don't render in these; ask the
  user for a real screenshot.) Add `MB_FAKE_PROFILES=60` / `MB_FAKE_DEVICES=40` for many
  saved devices / devices on the network, some with long names — never saved to disk,
  and their bridges don't start. Also without `MB_SNAPSHOT`, to look at the live window
  (quit the installed RoamRun first: only one runs, so its bridges pause meanwhile).

## Verify on a real iPhone before calling a change done

The bridge only proves itself end to end. After touching the relay, bridge,
watcher or CLI, check with the iPhone unlocked and its screen on:

1. `roamrun status <name> --wait 60` → ready
2. `xcrun devicectl device process launch --device <udid> <bundle id>`
3. lldb attach + a breakpoint hit (`device select`, `device process attach`)
4. `roamrun up <name> -d` / `down` leave no `dns-sd -P` or `log stream` behind

If `doctor` says the iPhone is asleep, ask the user to unlock it — that's not a
code bug.

Home/away decisions (bridge vs. "On this Wi-Fi") are logged at debug level,
one line each with the signal that decided: `log stream --level debug
--predicate 'subsystem == "io.github.mh-mobile.roamrun" AND category == "home"'`. The rules
live in `HomeRule` (ProxyBridge.swift) and are unit-tested — change them there.

What a bridge did earlier — each change of status or network, with what the relays
showed — is kept in the system log, without UDIDs or addresses: `log show --last 6h
--predicate 'subsystem == "io.github.mh-mobile.roamrun" AND category == "status"'`.

Tunnel ports are the most Apple-dependent part: relays open for newest…newest+16
and are reaped outside newest−32…newest+16. Each discovered port is logged at
debug level with whether a lookahead relay was already there (hit/miss) and the
jump from the previous one: `log stream --level debug --predicate
'subsystem == "io.github.mh-mobile.roamrun" AND category == "tunnel"'`. Misses or large
jumps after an iOS update mean the window needs retuning.

What `type` sent (keys, spaces among them, how long it took — never the text) is logged at
debug level: `log stream --level debug --predicate 'subsystem == "io.github.mh-mobile.roamrun"
AND category == "input"'`. Text that arrives short with a line here was dropped by the device.

## Branches

`main` holds what is released; `dev` is where the next version is made. Both take changes by pull
request only, whoever pushes (rulesets on GitHub: no direct push, no force push, no deletion).

| Pull request | Merged with |
|---|---|
| a feature or a fix → `dev` (`gh pr create --base dev`: the default branch is `main`) | `gh pr merge --squash` |
| a fix found while checking a release → `release/<version>` | `gh pr merge --squash` |
| `release/<version>` → `main` | `gh pr merge --merge` |
| a fix that can't wait, or a document about what is already released → `main` | `gh pr merge --merge` |
| `main` → `dev`, `main` → `release/<version>` | `gh pr merge --merge` |

- `release/<version>` is cut from `dev`; `dev` takes the next version's changes meanwhile. A release that can't
  wait for what is on `dev` (a fix of the released version) is cut from `main`: cut from `dev`, it would ship that too.
- A feature not ready to ship doesn't go into `dev`. Reverted on the release branch, it leaves `dev` too when
  `main` comes back, until that revert is reverted there.
- Whatever goes into `main` goes into `dev` right after, with a merge commit: squashed, `dev` doesn't hold `main`'s
  commits, and a later release can conflict. The rulesets can't require it (`dev` takes features' squashes).
  When it conflicts, resolve it on a branch from `dev` that merges `main` in, not on `main`, and merge that with a merge commit.
- If `main` changes while a release branch is open, `main` goes into that too, and what it touches is checked
  again: else what is released isn't what was checked.
- `release/*` has no ruleset, and CI runs there only for a pull request: its own into `main`, opened early as a draft, or one into it.
- "Closes #…" in a pull request into `dev` closes nothing: GitHub heeds it for the default branch only, and a
  squash doesn't take the description. Close the issue by hand once the release is out.
- No required status checks: CI doesn't run for documents alone, and their pull requests would wait forever.
- CI runs weekly on `main` alone. An advisory it finds fails pull requests into `dev` too:
  look into it on `main`, then bring `main` into `dev`.

## Releasing

0. `git fetch && git merge-base --is-ancestor origin/main origin/dev` (it fails if `main` hasn't come back into
   `dev`: do that first). Cut `release/<version>` from `origin/dev` (or from `origin/main`: see Branches). Bump
   `CFBundleShortVersionString` (shown by `roamrun --version`) and `CFBundleVersion` (+1 each release) in `Info.plist` there, and open its
   pull request into `main`. Run docs/release-checklist.md on real devices with a build of that branch.
1. Once it is checked and CI has passed: `git fetch && git merge-base --is-ancestor origin/main origin/release/<version>`
   (it fails if `main` changed since: see Branches), and no other pull request is open into the release branch
   (`gh pr list --base release/<version>`: GitHub deletes the branch when merged, and points them at `main`). Merge with a
   merge commit. The release is that commit on `main`, with the tree that was checked (`git diff <the branch's last commit> <it>`
   prints nothing): wait for CI on it too. Then bring `main` into `dev`.
   A fault found after this, before the tag, is a fix that can't wait: into `main`, and the release is then that commit.
2. In a fresh clone of that commit on `main` (a working copy can hold uncommitted changes), first
   `make roamrunctl-archives` → `roamrunctl-dist/`: roamrunctl's archives as CI built them from
   that same commit (it stops if no CI run of a push to `main` has passed for it), and their checksums.
   Then the dmg: `make release-dmg` → `RoamRun-<version>.dmg`, Developer ID
   signed, notarized and stapled — it fails otherwise (it checks `stapler validate`
   and `spctl`). It needs the Developer ID Application identity in the keychain,
   the notary profile from `xcrun notarytool store-credentials roamrun-notary`, and rustup.
   It fetches idevice from the fork at the commit `Cargo.toml` pins: that commit carries a tag
   there (`roamrun-<version>`) — tag a new pin before releasing, or the build stops when its branch goes.
   Plain `make dmg` is the ad-hoc developer build, never a release.
3. `gh release create v<version> RoamRun-<version>.dmg roamrunctl-dist/* --target <that commit's full sha> --title "RoamRun <version>" --notes …`
   — the tag must point at the commit the dmg was built from. Keep the notes'
   claims in line with the README.
4. Homebrew tap (`mh-mobile/homebrew-tap`, `Casks/roamrun.rb`): set `version`
   and `sha256` (`shasum -a 256` of the dmg), `brew style` + `brew audit --cask --online`, push.
   And `Formula/roamrunctl.rb` there (roamrunctl built from source; the tap alone holds it, as it
   holds the cask): the tag in `url`, the `sha256` of that tarball (`curl -L <url> | shasum -a 256`), `brew audit --formula`, and built
   once before the push — edited in the tap as Homebrew has it checked out (`cd "$(brew --repository mh-mobile/tap)"`),
   which is what this builds: `brew install --build-from-source mh-mobile/tap/roamrunctl && brew test roamrunctl`.
5. roamrunctl's install commands (its README) take the newest release's archives by name: once
   it is out, run each on its system — Linux, Windows, macOS (on Apple silicon and, if one is at
   hand, Intel), `brew install`, and
   `cargo install --locked --git … --tag v<version> roamrunctl` — and see `roamrunctl --version`
   say this version. The Introducer app (`iOS/`) isn't in a release: the notes say it is built from source.
6. The CI integrations download a roamrunctl release they pin; once this one is out, raise it, so
   that their users don't keep an older one:
   - `mh-mobile/roamrun-action`: `roamrunctl-version`'s default in `action.yml`, and its README's
     table. Its CI; then `mh-mobile/roamrun-ci-trial`'s `action.yml` with its `uses:` set to the new
     commit (it installs on the device through a relay: ask before running it), and with a relay of
     the previous release too, or raise the README's relay minimum. A tag `v1.<n>.0` and a Release,
     and `v1` moved to it. Workflows on `@v1` take it; on `@v1.0.0` or a commit, they don't.
   - `mh-mobile/bitrise-step-roamrun`: `roamrunctl_version`'s default in `step.yml` and its fallback
     in `step.sh`, its README's table and its `git::…@<tag>` examples; its CI; a tag `1.<n>.0` and a
     Release. It has no moving tag: users name the tag.
   - Then RoamRun's own docs, in one pull request to `main` (and `main` into `dev` after it): `docs/bitrise.md` and `.ja.md` name the
     Step's new tag, and `docs/ci.md` and `.ja.md` the action's new default roamrunctl.

## Rules

- Keep the skill (`skills/roamrun/SKILL.md`) in sync with CLI behaviour; it
  ships inside the app for `roamrun init`. Likewise `skills/roamrunctl/SKILL.md` with
  roamrunctl, whose archives carry it.
- Never mention inspecting or reverse-engineering other products in anything
  committed (README, comments, commit messages). Credit public sources only.
- Keep comments short; no multi-line narration of what the code already says.
- A closure's body goes on its own line, not after the `{` on the call's line: a breakpoint can then
  stop in it alone. `make format` keeps it so.
- A document says what the code does or what was run, and says so of what wasn't run. A Japanese
  document is written as Japanese from those facts, not translated sentence by sentence, and goes
  through `make lint-ja` (textlint, Node 20 or later): that sees the shape of sentences, not whether
  they read as a person's.
