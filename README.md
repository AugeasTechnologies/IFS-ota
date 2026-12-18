# IFS-ota

> © 2026 Augeas Technologies. All rights reserved. Proprietary software, licensed only to
> authorized operators. Not licensed for copying, redistribution, reverse-engineering or AI/ML
> use — see [NOTICE.md](NOTICE.md).

IonField Systems Control Center OTA channel. Public update channel for **IFS.exe** (the IonField
Systems Control Center desktop app, IFS Control Suite; source is private in
`AugeasTechnologies/ifs-control-suite`).

The app checks `latest.json` on launch and self-updates when a newer version is published.

## Status

Live update channel, read by installed copies of the app. Default branch: `main`. File names and
paths here are fetched by address, so nothing is renamed or moved.

## Layout

One file per purpose.

| File | Purpose |
|------|---------|
| `IFS.exe` | The app itself. Portable use: just download and run. Also what the self-updater fetches. |
| `IFS-Control-Suite.zip` | **The download to give a customer whose Windows flags `IFS.exe`.** Same app, but the program Windows launches is python.org's PSF-signed `python.exe`, which SmartScreen already trusts. Unzip, run the shortcut — no install, no admin. |
| `IFS-Setup.exe` | The installer (Start menu, Add/Remove Programs, auto-launch watcher). |
| `opta/plasma_opta.bin` | Opta station firmware, flashed by the app over USB. |
| `display/plasma_display.4XE` + `.cfg` | **Plasma StandAlone** touch-panel firmware, flashed via a 4D programmer. Never flash it onto a Universal Controller 4.1 (PureTip Controller) panel - it looks for `PLASMA~1.*` graphics on the uSD and the panel stays on "Mounting...". |
| `display-uc41/` | **Universal Controller 4.1 (PureTip Controller)** display firmware: `display-latest.json` and `display-emi.json` both = 4.1.39C, the bench-verified build (the only one kept; earlier builds are in git history). Program only; uses the `UNIVER~1.*`/`Universa.*` graphics already on the uSD. |
| `display-uc41/display-4140.json` | **4.1.40** (PureTip Controller design, hand-written 4DGL program, commit a5ce508). Program + its own graphics in `card-4.1.40/` (UC1-4.GCI, UCUI.PID, UCUI.MAN; pair 24033), uploaded over serial by IFS 1.0.150 or later after the program flash. Older IFS versions never read this file. The 4.1.39C graphics stay on the card, so 4.1.39C remains the way back. |
| `mac/IFS-Control-Suite-<ver>-mac-arm64.dmg` | **The Mac app** (macOS 11+, Apple silicon). Open the .dmg, drag IFS to Applications; the first launch needs right-click > Open (ad-hoc signed, not yet notarized). From 1.0.142 the Mac app updates itself from `mac/mac-latest.json` (one-click, like Windows). |
| `latest.json`, `mac/mac-latest.json`, `opta/opta-latest.json`, `display/display-latest.json` | The manifests: version, download URL, sha256, source stamp. |
| `display-uc41/display-4141.json`, `display-uc41/display-4143.json` | Later Universal Controller 4.1 (PureTip Controller) display builds, 4.1.41.2 and 4.1.43, each marked "TEST BUILD - bench only" in its manifest, with their programs (`uc41_display_<ver>.4XE` + `.cfg`) and graphics (`card-4.1.41/`, `card-4.1.41.2/`, `card-4.1.43/`). |
| `display-uc41/offer.json` | Names which Universal Controller 4.1 display build stations are offered. It only chooses between channels; their manifests are still signature-checked. |
| `eula/EULA.txt` | The licence agreement text stations show; see `eula/README.md`. |
| `test/` | Bench-test records. Test programs are posted under Releases as pre-releases, not kept in this folder. |
| `EULA.txt`, `LICENSE.txt`, `NOTICE.md`, `PRIVACY.md` | Licence, terms of use and privacy texts. |

There are deliberately **no zip *copies* of the exe**: the 2026-08-18 audit found
`IFS-portable.zip` / `IFS-Setup.zip` still carrying the 1.0.79 build two weeks after 1.0.80
shipped — duplicate artifacts drift. `IFS-Control-Suite.zip` is not that: it is a distinct
artifact (embedded-runtime build, not a repack of `IFS.exe`), rebuilt each release by
`scripts/build-bundle.ps1` and stamped in `latest.json` with its own `bundle_version` +
`bundle_sha256`, so drift is visible the moment it happens.

## Build and run

Nothing is built in this repository. The artifacts are built from the private source
repositories named under "Release rule" below, and installed apps download them from here.

## Release

Releases are published by hand, in these steps.

1. Bump `APP_VERSION` in the app's `backend.py` and rebuild `IFS.exe` (`build.ps1`).
2. Rebuild the bundle too (`scripts\build-bundle.ps1`) — it must never lag the exe.
3. Copy the new `IFS.exe` + `IFS-Control-Suite.zip` here; bump `version`, `bundle_version`,
   both sha256 fields (+ `notes`) in `latest.json`.
4. Commit + push. Installed apps pick it up automatically on next launch.
5. Submit the new `IFS.exe` to Microsoft as a known false positive (link in the section
   above). Every release is a new binary with zero reputation until the certificate is real.

`latest.json` schema: `{ "version": "x.y.z", "url": "<direct exe download>", "notes": "..." }`

### Release rule — no binary without its source committed first

**Nothing lands in this repo unless the exact source that built it is pushed first**, and the
manifest names it via `source_repo` + `source_commit`. Every artifact here flashes or controls
plasma hardware in the field; a binary whose source only exists on one laptop is unauditable and
unrebuildable (this happened: app 1.0.0→1.0.80 and panel 0.2.0 shipped from uncommitted source).

| Artifact | Source of truth |
|----------|-----------------|
| `IFS.exe` / `IFS-Setup.exe` / `mac/*.dmg` | `ifs-control-suite` |
| `opta/plasma_opta.bin` | `pureplate-standalone-firmware` |
| `display/plasma_display.4XE` | `Plasma-StandAlone-V0.1` (no repository of this name is on the account; see the stamp status below) |
| `display-uc41/*.4XE` | `puretip-controller-firmware` (4.1.39C = commit b31f412), stamped in each manifest |

Repository names in the stamps are the names at the time of release. `PlasmaKnife` and
`pureplate-standalone` are now `ifs-control-suite`; `opta-plasma-firmware` is now
`pureplate-standalone-firmware`; `plasma-charger-firmware` is now `puretip-controller-firmware`.
The old addresses redirect. Published manifests are signed and are not edited to follow a rename.

Stamp status as first recorded: `opta-latest.json` is stamped (1.3.0 = `opta-plasma-firmware@4c9477d`) and
`latest.json` is stamped (app 1.0.82 = `pureplate-standalone@0efacfc`; 1.0.81 was the first app release built from
committed source). Display 0.2.0 is still **not committed** — stamp it as part of catching that
repo up. Today `latest.json`, `mac/mac-latest.json`, `opta/opta-latest.json` and the
`display-uc41` manifests carry a stamp; `display/display-latest.json` (0.2.0) does not.

`latest.json` also carries **`installer_version`**. A machine whose app folder is read-only (a
Program Files install run by a normal user) updates *through* the installer, so an installer older
than the version being offered would install a downgrade and then be offered the same update again
on every launch — a silent loop. The app refuses that and names the installer to ask for.

As of 1.0.82 `build.ps1` builds and signs `IFS-Setup.exe` itself from the same `$ver` (the `.iss`
takes `/DAppVersion=` and no longer hardcodes a number), so the two cannot drift apart. If ISCC is
missing on the build machine the script says so and warns you **not** to raise `installer_version`.

### Manifests are signed

Every manifest here carries an Ed25519 `sig`. IFS 1.0.147+ refuses an unsigned or edited manifest, so any change to a manifest must be re-signed with `scripts/ota-sign.py` (ifs-control-suite repo) before it is pushed.

## Related repositories

| Repository | What it is |
|---|---|
| `ifs-control-suite` | IFS Control Suite app source (private) |
| `puretip-controller-firmware` | PureTip Controller 4.1 display and DSP firmware (private) |
| `pureplate-standalone-firmware` | PurePlate StandAlone Arduino Opta firmware (private) |
| `PlasmaConnect` | PlasmaConnect desktop app (private) |
| `puretip-ota` | Public Android update channel |

## Ownership

Binaries and manifests published by Augeas Technologies. Source is private.
Contact: info@augeastechnologies.com

## If Windows calls `IFS.exe` a trojan

It is a false positive with structural causes — a self-signed certificate that carries no
reputation, and a PyInstaller onefile binary that is brand-new on every release. The full
measured diagnosis lives in the app repo at `docs/ANTIVIRUS.md`.

What to do for a blocked customer, in order:

1. Point them at **`IFS-Control-Suite.zip`** (table above). It exists precisely for this.
2. Report the false positive to Microsoft: <https://www.microsoft.com/en-us/wdsi/filesubmission>,
   as *Software developer*, disputing the detection. Clears in ~24–72 h — but only for that
   binary, so it must be repeated per release while the certificate stays self-signed.
3. Do **not** tell them to add an antivirus exclusion. It trains customers to disable
   protection for us, and it is the exclusion that gets expensive if we are ever actually
   compromised.
