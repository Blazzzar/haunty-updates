# haunty-updates

The public update channel ("shelf") for the **Haunty** WordPress plugin
(slug `haunty`) — served by GitHub Pages at
`https://blazzzar.github.io/haunty-updates/`.

Sites running Haunty read `haunty.json` (which versions exist on the
`stable` and `beta` tracks, plus retained releases for one-click
rollback) and download the built zips from `zips/`.

Haunty is private, so its zips lie here sealed: only the site they were
made for can open them. The source lives in the private
[`haunty`](https://github.com/Blazzzar/haunty) repo.

**Don't edit this repo by hand** — `bin/publish-channel.sh` in the code
repo writes the manifest, adds the new zip, trims retention to the last
5 releases, and prunes unreferenced zips.
