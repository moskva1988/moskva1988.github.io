The pages behind https://moskva1988.github.io/ — the list of the programs and the
page of the ways to support their author (`support/`), opened from inside the programs.

New version of Voyage Tracker (`seafarers/voyage-tracker/`):
1. Make a release `voyage-tracker-<version>` in `moskva1988/moskva1988.github.io` with the two new guides
   as its files, `Voyage-Tracker-Install-EN.pdf` and `Voyage-Tracker-Install-RU.pdf` (same file names).
   The guides are not kept beside the page: every download goes through the release, so GitHub counts it.
2. In `seafarers/voyage-tracker/index.html` find the block "UPDATE HERE" (first lines of the page body).
3. Change the version number, the install link and the version in the two guide addresses there;
   nothing else on the page needs to change.
4. On the list `seafarers/index.html` change the number in the block "UPDATE HERE" (the Voyage Tracker card)
   to the same version.
5. Publish the pages as usual.

New version of Tuchka: the latest version on the list `apps/index.html` ("For everyone") is looked up from
the releases of `moskva1988/tuchka-app` when the page opens, so it refreshes by itself. The number written
in the Tuchka card is shown when that lookup fails: change it after each Tuchka release and publish the pages.
The same written number is beside the download button on Tuchka's own page, `site/index.html`: change it there too.

The download numbers: the Releases page of `moskva1988/moskva1988.github.io`, or
`gh api repos/moskva1988/moskva1988.github.io/releases --jq '.[] | .tag_name as $t | .assets[] | "\($t) \(.name) \(.download_count)"'`.
