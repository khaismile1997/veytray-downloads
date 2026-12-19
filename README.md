# Veytray Downloads

This repository hosts the Veytray downloads site. GitHub Pages publishes the root of `main`. The file `files/hosting-check.txt` checks that the download path serves files unchanged.

## Publishing a signed release

1. Use the approved signed and notarized release artifacts. Verify their checksums before staging. Keep each version/build filename unique and immutable.
2. In the first commit, add the ZIP, DMG, release notes and a versioned copy of the supplied `SHA256SUMS` under `files/`. Wait for Pages to deploy that commit. Fetch the files over anonymous HTTPS and compare their SHA-256 hashes with the approved release checksums.
3. Preserve the preceding signed feed and any files it references. In a separate commit, publish the new signed `appcast.xml` at the root. Keep its bytes exactly as generated. After Pages deploys, confirm anonymous HTTPS GET returns 200 and that the feed's SHA-256 matches the approved copy. For the first signed release, clear `FIRST_SIGNED_RELEASE` from the signing workflow's configuration after the feed is live.
4. If the feed needs rollback, republish the exact previous signed feed and verify its downloaded hash. Leave versioned artifacts at their original URLs. Restoring an earlier feed does not downgrade already updated installations.

Keep source code, QA builds and signing credentials out of this repository. Use the maintainer's normal authenticated GitHub access for publication. The public site requires no download tokens. [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
