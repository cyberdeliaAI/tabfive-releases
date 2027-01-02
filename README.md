# TabFive <a href="https://tabfive.app/"><img src="images/tabfive-box.png" alt="TabFive in an imagined 1990s software box with a floppy disk and user’s guide" align="right" width="41%"></a>

**TabFive for macOS** keeps two folders side by side. Pick files on the left, check their destination on the right, and press <kbd>F5</kbd> to review the copy.

[Tour](https://tabfive.app/#screenshots) · [Guide](manual/README.md) · [Shortcuts](https://tabfive.app/#shortcuts) · [All releases](https://github.com/cyberdeliaAI/tabfive-releases/releases)

## Download for macOS

**[Download TabFive 1.0.5 (6.6 MB)](https://github.com/cyberdeliaAI/tabfive-releases/releases/download/v1.0.5/TabFive-1.0.5.dmg)** · [SHA-256 file](https://github.com/cyberdeliaAI/tabfive-releases/releases/download/v1.0.5/TabFive-1.0.5.dmg.sha256) · [Release notes](https://github.com/cyberdeliaAI/tabfive-releases/releases/tag/v1.0.5)

Apple silicon · macOS 12 or later · Developer ID signed and notarized by Apple. The source archives contain the public documentation. First launch on macOS 12 still needs testing.

```sh
brew install --cask cyberdeliaAI/apps/tabfive
```

Already installed through Homebrew? Quit TabFive, run `brew update` and then `brew upgrade --cask cyberdeliaAI/apps/tabfive`.

## New in 1.0.5

- [Customize the toolbar](manual/README.md#set-up-your-workspace) with Terminal, your own commands and separators. Save a layout for each panel.
- [Review marked files](manual/README.md#review-a-group-of-files) with **Control-Shift-M**. Move them into a new folder with **Control-Shift-F7**, or use **Shift-F7** to create an empty folder in the opposite panel.
- [Browse matching folders](manual/README.md#browse-matching-trees) together with **Control-Shift-B**.
- [Search by size and date](manual/README.md#search-by-name-size-and-date), include archive names or use fuzzy matching in Quick Search.
- [Resume reading with F3](manual/README.md#read-a-log-and-choose-editors), follow a log with **L** and choose F4 editors by file type.
- [Monitor transfers](manual/README.md#monitor-a-transfer) from the Dock, enable optional completion alerts and inspect available space on a disk or share.

[See all 15 changes and installation instructions](https://github.com/cyberdeliaAI/tabfive-releases/releases/tag/v1.0.5).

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

The [illustrated guide](manual/README.md) covers everyday tasks, including [Classic panels](manual/README.md#classic-panels), [opening ZIP files](manual/README.md#browse-a-zip-archive), [reviewing a sync plan](manual/README.md#synchronize-folders) and [organizing connections](manual/README.md#organize-connections).

## Updates

In TabFive 1.0.2 or later, use **TabFive → Check for Updates…** for a one-time check. Automatic checks are off by default. You can enable a check at launch under **Settings → Updates**, at most once every 24 hours.

No GitHub account is required. The app checks public release information anonymously. If you have 1.0.1, download the current DMG manually. TabFive never downloads or installs a new version on its own.

## Community

[Discussions](https://github.com/cyberdeliaAI/tabfive-releases/discussions) · [Report a bug](https://github.com/cyberdeliaAI/tabfive-releases/issues) · [Sponsor](https://github.com/sponsors/cyberdeliaAI)

[Which shortcut do you reach for first?](https://github.com/cyberdeliaAI/tabfive-releases/discussions/1) Share your favourite key combinations or ask about working with two panes. Use sample paths in screenshots.

For bug reports, include your app version, operating system and steps to reproduce the problem.

## License

TabFive 1.0.5 is [freeware for personal and business use](License.txt). Open **TabFive → Licenses** for the full terms and third-party notices. Keep independent backups of important files.

[Release conventions](RELEASES.md) · [tabfive.app](https://tabfive.app/)
