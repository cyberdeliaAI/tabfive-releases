# Release conventions

Cyberdelia reserves `cyberdeliaAI/tabfive-releases` for approved TabFive distribution assets, release notes and documentation. No workflow in this repository creates releases or publishes builds. Keep it private during preparation.

## Private releases

Version 1.0.1 uses tag `v1.0.1` and the signed, notarized disk image `TabFive-1.0.1.dmg`. The app and bundle display `1.0.1`. Record the app revision in the release notes and calculate SHA-256 after stapling. The tag belongs to this documentation repository.

A versioned release can remain private. Public access and links on the website require a separate distribution decision. Version 1.0.1 has no update source. A build with optional checks can see only public releases, even when the person using it is signed in to GitHub in a browser.

## Stable channel

| Item | Convention |
| --- | --- |
| GitHub repository | `cyberdeliaAI/tabfive-releases` |
| Metadata | `https://api.github.com/repos/cyberdeliaAI/tabfive-releases/releases/latest` |
| Stable tag | `vMAJOR.MINOR.PATCH`, with three decimal components and no leading zeroes |
| Release page | `https://github.com/cyberdeliaAI/tabfive-releases/releases/tag/vX.Y.Z` |
| Apple silicon asset | `TabFive-X.Y.Z.dmg` |
| Download | `https://github.com/cyberdeliaAI/tabfive-releases/releases/download/vX.Y.Z/TabFive-X.Y.Z.dmg` |

The updater accepts a newer stable version and opens its release page on request. Drafts and prereleases do not count as stable updates. A tag alone does not create an update.

## Before the first public release

- Obtain Cyberdelia’s approval for public visibility and distribution. Review the complete repository history, branding, final license and third-party notices. Do not put private source, internal reviews, developer builds or credentials here.
- The anonymous updater cannot use a private repository. Ordinary development builds omit `TABFIVE_RELEASE_REPOSITORY`. Update-enabled builds use `cyberdeliaAI/tabfive-releases`. Do not embed a token. Verify the public update path before enabling it.
- Match the app version, bundle metadata, release tag, asset name and website download. Verify the artifact, signature, notarization, license notices and checksum. Test installation and upgrade on supported Macs. Publish approved assets only as release attachments.
- Verify the signed-out latest-release response and the actual DMG download. Update the download section, release notes, screenshots and guide together. Enable the matching version on the website only when the release is available to its intended audience.
