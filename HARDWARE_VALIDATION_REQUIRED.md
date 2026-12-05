# Hardware Validation Required

## To do: week of 7 December 2026

1. **TV retest (Chris).** 2.0.1 (4) with [#8](https://github.com/chrissotraidis/kidpad/pull/8) (screen flashing on a TV) is on Chris's iPad.
2. **Then the release.** The draft 2.0.1 release and its tag point at the previous main, so move the tag or release 2.0.2.

| Device | Pencil | Required API | Procedure | Expected | Actual | Status | Evidence |
|---|---|---|---|---|---|---|---|
| iPad Pro 12.9-inch (6th generation) | Apple Pencil | drawing latency and pressure-sensitive width | Install cleanly, download the Classic Pack, draw with Pencil and Wacky Brush, and vary contact pressure | Input stays responsive and produces useful fine-to-heavy width variation | Accepted by hands-on testing on 2026-08-23; latency described as substantially improved | complete | Physical Version 1 acceptance session |
| Compatible iPad | Apple Pencil 2/USB-C/Pro | altitude, azimuth, hover, double-tap, squeeze, roll, and full palm rejection | Hover, draw, gesture, and inspect diagnostics | Values reach normalized input and fallback paths remain stable | Not fully exercised in the Version 1 acceptance session | pending | Record device model, iPadOS version, Pencil model, and observed result |
