# Release conventions

Cyberdelia reserves `cyberdeliaAI/tabfive-releases` for approved TabFive distribution assets, release notes and documentation. No workflow in this repository creates releases or publishes builds. The app source is maintained separately.

## Releases

| Version | App revision | Signed and notarized disk image | Update checks |
| --- | --- | --- | --- |
| [1.0.5](https://github.com/cyberdeliaAI/tabfive-releases/releases/tag/v1.0.5) | `418d4fdd94e21e6ee1ecea19841ab6dd3f7eb6f9` | `TabFive-1.0.5.dmg` | Optional, automatic checks off by default |
| [1.0.4](https://github.com/cyberdeliaAI/tabfive-releases/releases/tag/v1.0.4) | `d9c8fd12e85d424b401a1137848183120ca7e08a` | `TabFive-1.0.4.dmg` | Optional, automatic checks off by default |
| [1.0.3](https://github.com/cyberdeliaAI/tabfive-releases/releases/tag/v1.0.3) | `b633257adcc3f39168d46e33b4325f7e637a87fb` | `TabFive-1.0.3.dmg` | Optional, automatic checks off by default |
| [1.0.2](https://github.com/cyberdeliaAI/tabfive-releases/releases/tag/v1.0.2) | `818494b78f3e98a10e4f7cfe65472437394377b9` | `TabFive-1.0.2.dmg` | Optional, automatic checks off by default |
| [1.0.1](https://github.com/cyberdeliaAI/tabfive-releases/releases/tag/v1.0.1) | `f194b066ebf90c9883d7cdbf0e475098bdfd7740` | `TabFive-1.0.1.dmg` | Disabled |

Record the app revision in the release notes and calculate SHA-256 after stapling. Each tag belongs to this documentation repository. The [freeware terms](License.txt) accompany versions 1.0.2 through 1.0.5.

Version 1.0.1 has no update source. From version 1.0.2 onward, a manual or optional automatic check reads public release information without using a GitHub account.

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

## Publishing checklist

- Obtain Cyberdelia’s approval for distribution. Review the complete repository history, branding, final license and third-party notices. Do not put private source, internal reviews, developer builds or credentials here.
- The anonymous updater cannot use a private repository. Ordinary development builds omit `TABFIVE_RELEASE_REPOSITORY`. Update-enabled builds use `cyberdeliaAI/tabfive-releases`. Do not embed a token. Verify anonymous access for every public release.
- Match the app version, bundle metadata, release tag, asset name and website download. Verify the artifact, signature, notarization, license notices and checksum. Test installation and upgrade on supported Macs. Publish approved assets only as release attachments.
- Verify the signed-out latest-release response and the actual DMG download. Update the download section, release notes, screenshots and guide together. Enable the matching version on the website only when the release is available to its intended audience.
