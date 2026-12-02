# KidPad

<p align="center">
  <img src="Resources/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" width="128" height="128" alt="KidPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 17+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-17%2B-0A84FF?logo=apple">
  <img alt="macOS via Mac Catalyst" src="https://img.shields.io/badge/macOS-Mac%20Catalyst-0A84FF?logo=apple">
  <img alt="Core Graphics canvas" src="https://img.shields.io/badge/renderer-Core%20Graphics-5E5CE6">
  <img alt="Native Swift recreation" src="https://img.shields.io/badge/code-native%20Swift%20recreation-F05138?logo=swift&amp;logoColor=white">
  <img alt="Physical iPad and iPhone tested" src="https://img.shields.io/badge/status-tested%20on%20iPad%20and%20iPhone-34C759">
  <img alt="Classic Pack downloaded after consent" src="https://img.shields.io/badge/Classic%20Pack-optional%20download-FF9F0A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="KidPad setup in PadMint" src="https://img.shields.io/badge/PadMint-guided%20setup-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the KidPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Kid Pix, native on iPhone and iPad: an unofficial recreation of Kid Pix 1.0, rebuilt in Swift for Apple Pencil, touch, sound and modern documents.**
KidPad aims to look, sound and behave like Kid Pix, with the familiar artwork,
sounds, tools, menus, stamps, brushes and playful interactions. It also runs on a
Mac through Mac Catalyst.

KidPad is a new native Swift implementation with a Core Graphics canvas and SwiftUI
and UIKit controls. It is not built from the original Kid Pix source code, and it
is not an emulator or a ROM port. Its behavior and optional Classic Pack of artwork
and sounds come from the pinned
[JSKidPix](https://github.com/vikrum/kidpix/tree/99c67f3427d229f7db60b03dcf19df4d8c2a8ecf)
project, a hand-built web reimplementation of Kid Pix. See
[about KidPad](docs/ABOUT.md) and its [historical provenance](docs/HISTORICAL_PROVENANCE.md).

<a id="create-a-local-unsigned-ipa"></a>
## Get KidPad

Download `KidPad-v2.0.0-unsigned.ipa` from the
[Version 2.0.0 release](https://github.com/chrissotraidis/kidpad/releases/tag/v2.0.0)
and check it against the `.sha256` file beside it. The universal IPA supports
iPhone and iPad on iOS or iPadOS 17 or later. Sign and install it for your device
with AltStore, another signing service or Xcode.

On first launch, KidPad explains the optional Classic Pack and asks before
downloading it. If you agree, it fetches 228 PNG and WAV files (about 2 MB) directly
from the pinned JSKidPix commit, verifies the whole pack and installs it privately.
No JavaScript or executable code is downloaded. If the download is refused,
interrupted or fails verification, the pack is not installed. See
[how the Classic Pack works](docs/ABOUT.md#how-the-classic-pack-works).

To make the same unsigned IPA yourself, run `Scripts/package_public_ipa.sh`
([build guide](docs/BUILDING.md#unsigned-iphone-and-ipad-ipa)).

## Current status

KidPad 2.0.0 is the current release. Version 2 adds a dedicated iPhone workspace
without changing the iPad layout. The iPhone layout was accepted on physical
hardware in portrait and landscape, including its compact toolbar, collapsible
File/Edit/Goodies menu, full-height canvas and two-finger zoom and pan. Version 1's
hands-on iPad testing remains the baseline for Apple Pencil drawing and pressure.

The [changelog](CHANGELOG.md) records 2.0.1, which fills a TV or monitor connected
to an iPad and lets PadMint open KidPad. Its GitHub release is still a draft.

| Area | Current result |
| --- | --- |
| Drawing | Pencil, line, rectangle, oval, Wacky Brush, fill, eraser, Undo and Redo |
| Apple Pencil | Coalesced input, predicted-stroke feedback and pressure-sensitive width |
| Creative tools | Electric Mixer, TNT, Alphabet, Rubber Stamps and Moving Van |
| Documents | Autosave, backup recovery, thumbnails, Save and PNG export |
| Layout | Full iPad workspace plus compact, collapsible iPhone layouts |

Some complex effects remain native approximations. See the
[parity matrix](docs/PARITY_MATRIX.md), [known issues](KNOWN_ISSUES.md) and
[hardware validation still required](HARDWARE_VALIDATION_REQUIRED.md). There is no
App Store or TestFlight release.

## Frequently asked questions

<details>
<summary><strong>Is this actually Kid Pix on iPad?</strong></summary>

That is the goal and the intended experience. KidPad recreates the recognizable
Kid Pix workspace, tools, artwork and sounds as a native iPhone and iPad app. It is
unofficial and independently developed.

</details>

<details>
<summary><strong>Does KidPad work on iPhone?</strong></summary>

Yes. Version 2 uses a dedicated compact iPhone layout while preserving the full iPad
interface. The same unsigned IPA supports both device families.

</details>

<details>
<summary><strong>How was KidPad made?</strong></summary>

KidPad's app, canvas, documents, touch input, Apple Pencil support and audio playback
were implemented as native Swift code using SwiftUI, UIKit and Core Graphics. The
pinned JSKidPix revision supplied the behavior catalog, option ordering, visual
reference, sound mapping and optional Classic Pack. The app does not run JavaScript
or emulate a Macintosh.

Development used AI-assisted software engineering for implementation, testing,
research, debugging and documentation. AI did not supply or recover original Kid Pix
source code. Project direction, physical-device testing and release acceptance were
performed by the maintainer. See [how it was made](docs/ABOUT.md#how-it-was-made).

</details>

<details>
<summary><strong>What is KidPad derived from?</strong></summary>

- Native application code: new KidPad Swift code.
- Tool behavior and presentation: studied from pinned JSKidPix.
- Classic artwork and sounds: downloaded from that pinned JSKidPix revision only
  after user consent.
- Original Kid Pix source code: not obtained or used.
- Original Macintosh executable: not bundled, translated or executed.

</details>

<details>
<summary><strong>Is it running the JSKidPix website?</strong></summary>

No. The product canvas and tools are native Swift code. An optional local web
reference exists only in the FidelityDev comparison profile. Public builds do not
compile that path or link WebKit.

</details>

<details>
<summary><strong>Is Kid Pix definitely in the public domain?</strong></summary>

Not established by this project. JSKidPix states that the original 1989 Kid Pix 1.0
was released into the public domain and publishes its repository under GPL-3.0. The
preserved 1989 application identifies itself as copyrighted and permits that version
to be distributed for free, but it does not publish source code or expressly
establish the status of every later image, sound, logo or trademark. KidPad reports
the upstream claim and the contrary uncertainty and claims no independent legal
clearance. See the [rights basis](docs/ABOUT.md#rights-basis-and-remaining-uncertainty).

</details>

<details>
<summary><strong>Why download the Classic Pack after installation?</strong></summary>

It keeps the native KidPad source and binary separate from the upstream data, makes
the source and license visible, gives the user a clear choice, and allows the app to
verify an exact immutable revision.

</details>

<details>
<summary><strong>Is this official?</strong></summary>

No. KidPad is not associated with Software MacKiev or another Kid Pix rights holder.

</details>

## Report a problem

[Open an issue](https://github.com/chrissotraidis/kidpad/issues/new/choose) with the
build or profile, your device and OS version, exact reproduction steps, the expected
behavior and a screenshot when it helps. Report security issues privately as
described in [SECURITY.md](SECURITY.md).

Never attach credentials, signing material, private documents or FidelityDev and
reference assets.

## Build and contribute

Development uses a Mac with Xcode and an iPhone or iPad Simulator runtime:

```bash
Scripts/build_public.sh
Scripts/verify_public_repo.sh
```

Focused fixes, documentation improvements, clean-room assets and reproducible bug
reports are welcome. Don't commit credentials, signing material, copied historical
assets or a local JSKidPix reference bundle.

[Build instructions](docs/BUILDING.md) · [Contribution guidelines](CONTRIBUTING.md) ·
[Release checklist](docs/RELEASE_CHECKLIST.md) · [Project map](docs/BUILDING.md#project-map)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for KidPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup and installing, share how it runs on your device, and
hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/kidpad/issues)
with your device, its OS version and the steps that led to it.

## License

KidPad's native source is licensed under the [Apache License 2.0](LICENSE).
Third-party and downloaded material has separate terms documented in
[NOTICE](NOTICE), [RIGHTS_AND_LICENSES.md](RIGHTS_AND_LICENSES.md) and
[docs/THIRD_PARTY_FONTS.md](docs/THIRD_PARTY_FONTS.md).

## Legal

Kid Pix was created by Craig Hickman. KidPad credits the
[JSKidPix project](https://github.com/vikrum/kidpix) as its pinned behavior and
Classic Pack source. KID PIX is a registered trademark of Software MacKiev. KidPad
is an independent project and is not endorsed by or affiliated with the trademark
owner. The full rights and trademark explanation is in
[about KidPad](docs/ABOUT.md#rights-basis-and-remaining-uncertainty).
