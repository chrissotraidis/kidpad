# TV retest release hold

TV and HDMI changes merged on `main` after `v2.0.1` are intentionally held from a public GitHub Release until verified by hand on a physical TV with a controller. TV display and audio behavior often needs iterative hardware fixes, so no new public release will be published until that check passes (the `v2.0.1` GitHub release remains a draft pointing at the earlier `v2.0.1` tag, with `v2.0.0` as the latest published release).

## Merged PRs waiting on release

- [#8](https://github.com/chrissotraidis/kidpad/pull/8): Keep TV audio running between KidPad sounds (TV audio flash fix).

## Next step

Once the physical TV retest passes on iPad, either move the `v2.0.1` tag or publish `v2.0.2` from `main` after completing the release checklist in [`RELEASE_CHECKLIST.md`](RELEASE_CHECKLIST.md).
