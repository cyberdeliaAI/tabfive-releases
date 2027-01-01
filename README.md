# TabFive <a href="https://tabfive.app/"><img src="images/tabfive-box.png" alt="TabFive in an imagined 1990s software box with a floppy disk and user’s guide" align="right" width="41%"></a>

**TabFive for macOS** keeps two folders side by side. Pick files on the left, check their destination on the right, and press <kbd>F5</kbd> to review the copy.

[Tour](https://tabfive.app/#screenshots) · [Guide](manual/README.md) · [Shortcuts](https://tabfive.app/#shortcuts) · [All releases](https://github.com/cyberdeliaAI/tabfive-releases/releases)

## Download for macOS

**[TabFive 1.0.4 for macOS →](https://github.com/cyberdeliaAI/tabfive-releases/releases/tag/v1.0.4)**<br>Apple silicon · macOS 12 or later · First launch on macOS 12 still needs testing.

**[Download TabFive 1.0.4 (6.5 MB)](https://github.com/cyberdeliaAI/tabfive-releases/releases/download/v1.0.4/TabFive-1.0.4.dmg)** · [SHA-256 file](https://github.com/cyberdeliaAI/tabfive-releases/releases/download/v1.0.4/TabFive-1.0.4.dmg.sha256)

The app is signed with Developer ID and the disk image is notarized by Apple. The source archives contain this documentation repository.

## New in 1.0.4

- Right-click the new **T5** icon in the Dock while TabFive is running to open a tab, jump to a folder, manage connections, check Activity or open Settings.
- Choose [**Classic**](manual/README.md#classic-panels) under **Settings → Display → Panel style**. Press **Shift-Command-J** for Quick Places and type to search.
- [Save synchronization profiles](manual/README.md#synchronize-folders) and exclude names such as `*.tmp;node_modules`. Opening a profile only compares the two folders.
- See [copy and move estimates](manual/README.md#copy-to-the-other-panel) and cancel the final move check with **Command-period**.

## From one folder to another

Open a folder of sample photos in one panel and an empty folder in the other. The blue path bar shows which panel is active. Each side remembers its own tabs, cursor and sort order.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/dark.webp">
  <img src="images/light.webp" alt="TabFive with Atlas open on the left and Delivery on the right. The blue bar marks the active folder.">
</picture>
</p>

| Key | Try it |
| --- | --- |
| <kbd>Tab</kbd> | Switch between [the two panels](manual/README.md#two-independent-panels). |
| <kbd>Space</kbd> | [Mark a photo](manual/README.md#mark-several-files). Press again to clear the mark. |
| <kbd>F3</kbd> | [Read a text file](manual/README.md#read-a-text-file) without leaving the folder. |
| <kbd>F5</kbd> | [Review the destination](manual/README.md#copy-to-the-other-panel). Press <kbd>Esc</kbd> to cancel. |

On some Mac keyboards, hold <kbd>Fn</kbd> with a function key.

## Before you change a file

| [Compare two drafts](manual/README.md#compare-two-files) | [Rename a batch](manual/README.md#rename-a-batch) |
| --- | --- |
| [![Two versions of Field notes.txt with differences highlighted](images/compare.webp)](images/compare.webp) | [![Camera filenames alongside the proposed Atlas filenames](images/rename.webp)](images/rename.webp) |
| Mark two files. Press <kbd>Shift</kbd> + <kbd>F3</kbd> and use <kbd>Enter</kbd> to jump to the next difference. | Mark a set of photos. Press <kbd>Control</kbd> + <kbd>M</kbd> to check each new name before applying it. |

The [illustrated guide](manual/README.md) covers all 15 topics, including [Classic panels](manual/README.md#classic-panels), [opening ZIP files](manual/README.md#browse-a-zip-archive), [reviewing a sync plan](manual/README.md#synchronize-folders) and [organizing connections](manual/README.md#organize-connections).

## Updates

In TabFive 1.0.2 or later, use **TabFive → Check for Updates…** for a one-time check. Automatic checks are off by default. You can enable a check at launch under **Settings → Updates**, at most once every 24 hours.

No GitHub account is required. The app checks public release information anonymously. If you have 1.0.1, download the current DMG manually. TabFive never downloads or installs a new version on its own.

## Community

[Discussions](https://github.com/cyberdeliaAI/tabfive-releases/discussions) · [Report a bug](https://github.com/cyberdeliaAI/tabfive-releases/issues) · [Sponsor](https://github.com/sponsors/cyberdeliaAI)

[Which shortcut do you reach for first?](https://github.com/cyberdeliaAI/tabfive-releases/discussions/1) Share your favourite key combinations or ask about working with two panes. Use sample paths in screenshots.

For bug reports, include your app version, operating system and steps to reproduce the problem.

## License

TabFive 1.0.4 is [freeware for personal and business use](License.txt). Open **TabFive → Licenses** for the full terms and third-party notices. Keep independent backups of important files.

[Release conventions](RELEASES.md) · [tabfive.app](https://tabfive.app/)
