# saidso-dist

Public release artifacts for **Saidso**, a private-by-design dictation app for macOS.
Everything runs on your machine: no API keys, no cloud, no account.

Source lives in the private `dohgren78/saidso` repo. This repo holds only the signed DMG
and the Sparkle appcast.

## Download

**[Download the latest release](https://github.com/dohgren78/saidso-dist/releases/latest/download/Saidso.dmg)**
or visit [getsaidso.com](https://getsaidso.com).

- Requires macOS 14 (Sonoma) or later, Apple silicon or Intel.
- Signed with a Developer ID certificate and notarized by Apple.
- No Homebrew, terminal or extra downloads. The speech engine ships inside the app.

Open the DMG and drag Saidso to Applications. On first launch it walks you through the
permissions it needs and what it can do.

## Updates

Saidso updates itself through [Sparkle](https://sparkle-project.org). The feed is
`appcast.xml`, published as an asset on each release and always reachable at
`releases/latest/download/appcast.xml`. Each update is EdDSA-signed; the app verifies the
signature before installing.

You can also just download the newest DMG above and replace the app.

## What is in each release

| Asset | Purpose |
| --- | --- |
| `Saidso.dmg` | Stable name, always the newest build. This is what the website links to. |
| `saidso-<version>.dmg` | The same build under an immutable, versioned name. Sparkle points here. |
| `appcast.xml` | The Sparkle update feed. |

Release notes for every version are on the
[releases page](https://github.com/dohgren78/saidso-dist/releases).

## Reporting a problem

Issues on this repo are fine for anything about downloading, installing or updating.
For everything else, contact details are on [getsaidso.com](https://getsaidso.com).
