# TabFive · Illustrated user’s guide

[Back to TabFive](../README.md)

The screenshots show fictional files and connections in TabFive 1.0.4 for macOS. These examples use default shortcuts. On some keyboards, hold Fn with a function key.

1. [Two independent panels](#two-independent-panels)
2. [Dark appearance](#dark-appearance)
3. [Classic panels](#classic-panels)
4. [Mark several files](#mark-several-files)
5. [Copy to the other panel](#copy-to-the-other-panel)
6. [Filter a folder](#filter-a-folder)
7. [Read a text file](#read-a-text-file)
8. [Compare two files](#compare-two-files)
9. [Rename a batch](#rename-a-batch)
10. [Browse a ZIP archive](#browse-a-zip-archive)
11. [Create an archive](#create-an-archive)
12. [Synchronize folders](#synchronize-folders)
13. [Organize connections](#organize-connections)
14. [Adjust the display](#adjust-the-display)
15. [Customize shortcuts](#customize-shortcuts)

## Two independent panels

**Tab**

Switch between panels with Tab. Each side keeps its own tabs, cursor and sort order. Here, Atlas is open on the left and Delivery on the right.

Press **Shift-Command-J** in either panel to open Quick Places. Type to filter favourites and volumes and search recent folders and saved connections. Press **Option-1** through **Option-9** to choose a visible numbered destination.

Right-click the **T5** icon in the Dock while TabFive is running. Choose **New Tab**, **Quick Places…**, **Servers**, **Connect to Server…**, **Activity** or **Settings…**. Finish an open dialog, rename or preview first.

![TabFive in light mode with Atlas and Delivery open on separate volumes.](../images/light.webp)

## Dark appearance

**TabFive → Appearance**

Choose Dark from the Appearance menu, or choose System to follow macOS. The blue path bar identifies the active panel in either appearance.

![The same folders in dark mode, with the Atlas guide selected on the left.](../images/dark.webp)

## Classic panels

**Settings → Display → Panel style → Classic**

The blue panels use white for folders, cyan for files and yellow for marks. Three photos are marked below. The turquoise cursor rests on a different file. Choose **Standard** to switch back. The panel style applies to both sides independently of the macOS appearance.

![Classic blue panels with three JPEGs marked in yellow and the cursor on Ferry schedule.pdf.](../images/classic.webp)

## Mark several files

**Shift + Space**

Press Shift-Space to mark a file and step down. Space toggles a mark without moving. In Standard, the three marked photos stay red when the cursor moves to the PDF.

![Three marked JPEGs and a separate cursor on Ferry schedule.pdf.](../images/marks.webp)

## Copy to the other panel

**F5**

Press F5 to review the marked files and destination. The other panel supplies the destination folder. Check the path before choosing Copy, or press Escape to cancel.

From 1.0.3 onward, select **Verify copies on local and mounted volumes** in the F5 dialog to check the contents of each file before putting it in place. Press **Command-period** during the check to cancel. Files that have already finished stay in place. Set the default in **Settings → Operation**. Verification takes extra time, especially over a network.

When you type an upload address or a destination inside a ZIP, the saved preference leaves that operation on its own checks. If you explicitly enabled verification for this copy, clear it to upload or confirm the switch to ZIP checks. For one file, use `photos.zip/` to add it to an existing ZIP and `photos.zip` to copy under that name.

For local and mounted folders, **F5** and **F6** estimate the size, free space and existing names. You can start immediately. Editing the destination hides the estimates for the old location. Volumes mounted inside a folder are skipped and reported. Select such a volume directly to copy it.

During **Checking move**, press **Command-period** to stop the comparison. Completed copies stay in place. The file being checked and any originals still awaiting removal stay at the source. Check both locations before retrying.

![Copy dialog for three photos with 14.4 MB selected and 12.6 GB free on Vault.](../images/copy.webp)

## Filter a folder

**Control + S**

Type `*.jpg;*.pdf` to show JPEG and PDF files side by side in the same list. Enter keeps the filter. Escape clears it. Hidden marks do not count while filtered out.

![The quick filter shows 14 matches for the JPEG and PDF patterns.](../images/filter.webp)

## Read a text file

**F3**

Press F3 on a local text file. Use 1 for text, 2 for binary, 3 for hex or 4 for metadata. Press Q for Quick Look. Escape closes the viewer when idle.

![Field notes.txt open in the read-only text viewer with its four display modes.](../images/viewer.webp)

## Compare two files

**Shift + F3**

Mark two files and press Shift-F3. The two versions appear side by side. Press Enter to jump to the next difference, or Backspace for the previous one.

![Guide draft.txt and Guide final.txt with five groups of differences highlighted.](../images/compare.webp)

## Rename a batch

**Control + M**

Mark the photos and open Rename many files. Set Name to Atlas-[C] and digits to 3. Check Atlas-001.jpg and the remaining proposals before choosing Rename.

![Sixteen photos with camera filenames and a preview of the new numbered names.](../images/rename.webp)

## Browse a ZIP archive

**Enter**

Press Enter on a ZIP to browse its contents in the current panel. Mark entries and press F5 to review where to copy them. Backspace goes up one level.

![Folders and files inside Atlas assets.zip on the left, with Delivery on the right.](../images/archive.webp)

## Create an archive

**Option + F5**

Mark the files and press Option-F5. Select a format, check the destination and choose whether to leave out macOS metadata. Choose Pack to start.

From 1.0.3 onward, **Settings → Archives** lets you choose the source folder or the opposite panel as the suggested destination for packing and extraction separately. Check the proposed path before confirming.

![The Pack dialog for three files with ZIP selected.](../images/pack.webp)

## Synchronize folders

**Control + Shift + S**

Open both folders and compare them. Check the direction, comparison method and arrows on each row. An arrow toward an existing file means replacement. Review all changes before choosing Synchronize.

For local or mounted folders, press **Command-S** to save both paths and their comparison options. **Command-O** opens Profiles. Opening a profile compares the folders without starting any file operations. Mount any missing volume first.

Use **Exclude…** (**Command-E**) to leave names out of the plan. For example, enter `*.tmp;node_modules` and compare again. A new comparison clears manual row choices. Select the excluded count to inspect skipped paths. In a partial folder, excluded items and their enclosing folders stay in place.

**View** filters only the preview. Choose **All** to review the full plan. **Synchronize** includes hidden actions and asks for confirmation when any are hidden.

![Two-way synchronization preview with 22 items to copy right and six to copy left.](../images/sync.webp)

## Organize connections

**Control + F**

Press Control-F to see saved connections. Use F7 to make a folder and F6 to move a profile. Type to filter the list. Choose Connect only when ready.

From 1.0.3 onward, press **Command-1** for the left panel or **Command-2** for the right and choose **Network**. TabFive searches once for nearby SMB servers. Select a server and press Enter to choose a share through macOS. If the server is absent, use **Command-K** to enter its address.

Select **Save in Connections after connecting** to review and save a share. For a share already opened through TabFive, use **Control-F → Save current SMB location…** to include the subfolder you are viewing.

![Fictional SFTP and FTPS profiles arranged in Publishing, Storage and Studio folders.](../images/connections.webp)

## Adjust the display

**Command + ,**

Open Settings, choose Display and press Tab to reach its options. Adjust text size, row height or the buttons between panels. Changes take effect immediately.

From 1.0.3 onward, choose binary units under **Display** to see sizes such as KiB, MiB and GiB. Under **Mouse**, enable **Open folders while dragging over them** for a temporary folder preview. Review the destination after dropping the files.

Choose **Display → Panel style → Classic** for blue panels, white folders, cyan files and yellow marks. Choose **Standard** to switch back. The macOS appearance setting is independent.

Under **Privacy & Access**, review folder, disk and local network permissions. Full Disk Access is optional. If macOS offers **Choose Folders**, you can limit access to the folders you need.

After installing TabFive in Applications, use **Operation → Default file browser…** for compatible *Reveal in Finder* commands or **Default app for folders…** to open folders. Reopen other apps after changing these settings. Some apps always use Finder. Choose **Restore Finder** for each role you changed before removing TabFive.

![Display settings with the Panel style control set to Standard.](../images/settings.webp)

## Customize shortcuts

**Help → Keyboard Shortcuts**

Review Commander alternatives or switch to All commands to edit a binding. Check the Changes tab before choosing Apply. Cancel leaves the draft unapplied.

![Keyboard shortcuts with the Commander tab selected and optional bindings listed.](../images/keys.webp)
