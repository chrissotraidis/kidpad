# About KidPad

What KidPad is, how it was made, how the optional Classic Pack works, and the
rights basis behind it. The [README](../README.md) has the short version.

![KidPad Version 1 running on a physical iPad](readme/kidpad-ipad-v1.png)

KidPad is a native recreation of the classic Kid Pix experience for iPhone, iPad, and Mac. It aims to look, sound, and behave like Kid Pix, using the familiar artwork, sounds, tools, menus, stamps, brushes, and playful interactions available through the pinned [JSKidPix](https://github.com/vikrum/kidpix) project.

The experience is deliberately recognizable. This is not a loosely inspired drawing app with a retro skin. KidPad's purpose is to make Kid Pix feel at home on modern Apple devices.

> **In one sentence:** KidPad is Kid Pix for iPhone and iPad, recreated natively and released as an independent, unofficial project.

## What KidPad is

- A new native Swift implementation of the Kid Pix drawing experience.
- A Core Graphics canvas with SwiftUI and UIKit controls, not a browser canvas.
- An iPhone and iPad app with touch input, Apple Pencil pressure on iPad, two-finger zoom and pan, autosave, recent drawings, and PNG export.
- A recreation that uses the classic artwork and sounds downloaded from a pinned JSKidPix revision after the user approves the download.
- A project that also runs on macOS through Mac Catalyst.

## What KidPad is not

- It is not an official Kid Pix release, update, or product from Software MacKiev.
- It is not built from the original commercial Kid Pix source code.
- It is not an emulator, virtual machine, or old Macintosh application.
- It is not a wrapper around the JSKidPix website.
- It does not bundle the Classic Pack inside the public repository or IPA.
- It does not claim that the KID PIX trademark or every historical asset has been independently cleared by this project.

## How it was made

KidPad uses the pinned [`vikrum/kidpix@99c67f3`](https://github.com/vikrum/kidpix/tree/99c67f3427d229f7db60b03dcf19df4d8c2a8ecf) project as its behavior and asset reference.

JSKidPix is itself a hand-built HTML and JavaScript reimplementation of Kid Pix,
not a publication or translation of the original Macintosh source. Its public
issue history documents a combination of controlled observation, comparison,
targeted reverse engineering of the 1989 executable, explanations from Craig
Hickman, and established open-source graphics algorithms. KidPad begins from
that public reference and rebuilds the experience again for native Apple
platforms.

1. **The tools were studied.** KidPad follows the tool catalogs, menus, brush choices, sounds, and visible behavior exposed by that exact JSKidPix revision.
2. **The drawing engine was rebuilt.** Pencil, shapes, Wacky Brush, Electric Mixer, Fill, Eraser, Alphabet, Rubber Stamps, Moving Van, Undo, documents, and input handling were implemented as native Swift code.
3. **The interface was adapted for iPhone and iPad.** iPad keeps the full classic workspace, while iPhone uses compact paged controls, a collapsible menu bar, a full-height canvas, and two-finger navigation without drawing. Both layouts retain left-handed mode and touch-sized controls; iPad also supports Apple Pencil pressure.
4. **The classic presentation was restored.** After installation, the app can use the familiar PNG and WAV resources from the pinned JSKidPix Classic Pack.
5. **The public build was separated from the pack.** Release builds contain the native app and a separately licensed font, while the optional Classic Pack is obtained only after the user chooses to download it.

The result is a native recreation, not a mechanical conversion of JavaScript and not an emulated copy of the old application. KidPad Version 1 did not use the original Kid Pix source code or translate its compiled 68K executable. Some complex effects therefore remain native approximations; [`docs/PARITY_MATRIX.md`](PARITY_MATRIX.md) records those differences.

The complete development lineage, archival investigation, AI-assisted
engineering process, reused-media boundary, and remaining unknowns are recorded
in [`docs/HISTORICAL_PROVENANCE.md`](HISTORICAL_PROVENANCE.md).

## How the Classic Pack works

KidPad's public source tree and IPA do not contain the classic artwork or sounds.

On first launch:

1. KidPad explains what the Classic Pack contains and where it comes from.
2. The user chooses whether to download it.
3. KidPad fetches 228 PNG and WAV data files directly from the immutable JSKidPix commit above.
4. The app verifies the complete file catalog and whole-pack SHA-256 digest.
5. Only a complete, verified pack is installed in the app's private Application Support directory.
6. The native workspace opens and uses those resources for its interface, stamps, brushes, and sounds.

No JavaScript or executable code is downloaded or run. If the download is refused, interrupted, or fails verification, the pack is not installed.

## Rights basis and remaining uncertainty

This section explains the project's distribution basis. It is not legal advice or a guarantee of clearance.

### Native KidPad code

KidPad's Swift, SwiftUI, UIKit, Core Graphics, tests, build scripts, and documentation are original project code released under the [Apache License 2.0](../LICENSE).

### JSKidPix and the Classic Pack

The upstream JSKidPix repository:

- is published under the [GNU General Public License v3.0](https://github.com/vikrum/kidpix/blob/99c67f3427d229f7db60b03dcf19df4d8c2a8ecf/LICENSE);
- publicly provides the PNG and WAV files used by the Classic Pack; and
- states in its README that the original 1989 Kid Pix 1.0 was released into the public domain.

KidPad relies on that upstream publication, license, and statement as the basis for obtaining the pack. It pins one immutable commit, sends users to the upstream source and license, requires an affirmative download choice, and does not redistribute the pack inside the KidPad repository or application binary.

That structure makes the source of every downloaded file explicit, but it does not independently prove that every historical image, sound, logo, or other underlying work is in the public domain or was separately cleared by the upstream publisher. Public availability alone is not proof of ownership. The detailed boundary is documented in [`RIGHTS_AND_LICENSES.md`](../RIGHTS_AND_LICENSES.md), [`NOTICE`](../NOTICE), and [`AssetLedger.json`](../AssetLedger.json).

### Name and trademark

[Software MacKiev identifies KID PIX as its registered trademark](https://www.natura.kidpix.com/techsupport/winkidpix/support.html?ext=yes). KidPad uses the words “Kid Pix” to identify the experience being recreated, but KidPad is a separate product name and this project is not affiliated with, endorsed by, sponsored by, or licensed by Software MacKiev or any other Kid Pix rights holder.

In practical terms: this is intended to be Kid Pix on iPhone and iPad, but it is not an official Kid Pix release.

## Version 2 status

| Distribution path | Status |
| --- | --- |
| Build from source with Xcode | Available |
| Run on iPhone, iPad, and Mac Catalyst | Available |
| Create a local unsigned IPA | Available through `Scripts/package_public_ipa.sh` |
| Download the universal iPhone and iPad IPA | [KidPad Version 2.0.0, unsigned](https://github.com/chrissotraidis/kidpad/releases/download/v2.0.0/KidPad-v2.0.0-unsigned.ipa) |
| App Store or TestFlight | Not announced |

Version 2 adds a dedicated iPhone workspace without changing the accepted iPad layout. The iPhone layout was accepted on physical hardware in portrait and landscape, including its compact toolbar, collapsible File/Edit/Goodies menu, full-height canvas, and two-finger zoom and pan. Version 1's iPad hardware acceptance remains the baseline for Apple Pencil drawing and pressure response. The Version 2 IPA supports both iPhone and iPad.

Source publication, unsigned IPA distribution, and marketplace release are
intentionally separate gates. See the
[`public release checklist`](RELEASE_CHECKLIST.md) and
[`changelog`](../CHANGELOG.md) for the release record and remaining work.

## What works

| Area | Current result |
| --- | --- |
| Canvas | Native 1920 x 1200 raster document with platform-adaptive presentation and two-finger navigation |
| Drawing | Pencil, line, rectangle, oval, Wacky Brush, fill, eraser, Undo, and Redo |
| Apple Pencil | Coalesced input, predicted-stroke feedback, and pressure-sensitive width |
| Creative tools | Electric Mixer, TNT, Alphabet, Rubber Stamps, and Moving Van |
| Workspace | File, Edit, and Goodies menus with click-away dismissal |
| Layout | Full iPad workspace plus compact, collapsible iPhone layouts in portrait and landscape |
| Documents | Autosave, backup recovery, thumbnails, Save, and PNG export |
| Audio | Goodies mute control and bounded sound playback |
| Platforms | iOS 17 or later, iPadOS 17 or later, and macOS through Mac Catalyst |
