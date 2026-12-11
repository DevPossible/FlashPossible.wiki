# Creating a Drive

This page covers building a drive with **Create USB**, updating a stick you already built, and building onto an internal disk.

> **WARNING: a full build erases the whole drive.** Everything on the disk you select is permanently erased, including any files partition on it. Check the drive's name and size, and copy anything you want to keep first. Updating an existing stick (see below) does not erase it.

## Before you start

You need:

- Ventoy downloaded. See [Getting Started](Getting-Started).
- At least one image in your project, and every image on your computer. **Create USB** stays disabled while an image is missing or a download is running. Hover over the button to see why it is disabled.
- A drive big enough for the project. The panel shows the numbers (see below).

## Choose the target drive

In the toolbar, open the **Target** list and pick your drive. Each entry shows the drive's model and size.

- FlashPossible rescans for drives every few seconds. Select **↻** to rescan at once.
- The list says **— no removable drives —** when it finds none.
- The drive running your operating system is marked **(system disk)** and cannot be selected. FlashPossible also refuses to write to it.
- Internal disks are hidden by default. See [Internal disks](#internal-disks).

The **USB project** panel shows a card for the chosen drive, with its connection type (such as USB), **removable** and **internal disk** badges, its device name and its mount points.

## Check that it fits

The panel above the tabs shows the space for your project:

| Field | Meaning |
|-------|---------|
| **Planned stick size** | The size you plan to use. Optional. Type a size in GB, or pick one from the list. Handy for planning before you own the drive |
| **Drive** | The target drive's capacity |
| **Files partition** | Space set aside for your own files |
| **For images** | The drive, minus the files partition and Ventoy's own space |
| **Free now** | Free space on the stick right now. A full build shows **Erased on build** because it frees everything |
| **Selected** | Images plus persistence files in the project |
| **After build** | What is left once the project is on the stick, or **Short** by how much |

A bar shows how full the drive would be. Messages appear below it. Errors, marked with a stop sign, mean the build cannot work as set up, so fix them first. Examples are **Doesn't fit** (which disables **Create USB**), FAT32 files over 4 GB, and a missing persistence type. Warnings, marked with a caution sign, are advice only. Examples are **Nearly full**, **Over the planned size**, and an image whose size is unknown.

## Drive settings

On the **Settings** tab of the **USB project** panel:

| Setting | Notes |
|---------|-------|
| **Project name** | Saved with the project |
| **Label** | A short project label, up to 11 characters. The default is `FLASHPOSS` |
| **Filesystem** | The format for the partition that holds your images: **exFAT (recommended)**, **NTFS** or **FAT32 (4 GB file limit)**. Use exFAT unless you have a reason not to |
| **Planned stick size** | As above |
| **Secure Boot support** | On by default. It installs Ventoy with Secure Boot support |
| **Bypass Windows 11 hardware checks** | On by default. See [Windows Images](Windows-Images) |

FAT32 cannot hold any file over 4 GB, which includes many installers and any 4 GB persistence file. FlashPossible warns you.

The drive uses a GPT partition table.

## Create the drive

1. Select **Create USB**.
2. If you use the free edition and the project is over its limits, an **Upgrade FlashPossible** dialog explains why. See [Free and Licensed](Free-and-Licensed).
3. FlashPossible checks the drive. What happens next depends on what is on it.

### A blank drive, or one without Ventoy

The **Erase and build this USB?** dialog opens. It names the drive and its size, and states that everything on it will be permanently erased.

1. Optionally tick **Create a separate files partition at the end of the disk**, and set its **Size** in GB. **Max N GB** fills in the largest size that fits. See [Persistence and Files](Persistence-and-Files).
2. If the drive already has a files partition, a second warning names it. Type its name in the box to confirm erasing it as well.
3. Type the drive's name, exactly as shown, in the box.
4. Select **Erase & create**. The button stays disabled until the names match.

### A stick that already has Ventoy

FlashPossible offers to update it instead of erasing it. The dialog is **Update this stick?**, or **Re-apply this project?** if every image is already there.

- **Sync** (or **Re-apply**) updates an older Ventoy bootloader, which needs administrator approval. It copies only the images that are missing or have a different size, then rewrites the boot menu, theme and settings. It keeps images with the same name and size, your persistence data and the existing partition layout. It does not delete anything from the stick.
- **Add files partition** creates a files partition on a stick that has none. It works only if the stick has unused space at the end. Otherwise it needs a full reinstall. This button appears when your project asks for a files partition and the stick has none.
- **Full reinstall (erase)** or **Force reinstall (erase)** erases the drive and builds it again. It leads to the erase dialog above, with the same warning.
- **Cancel** closes the dialog and changes nothing.

Sync needs enough free space for the images it adds. If there is not enough, the panel shows **Not enough free space to add these images**. Free space on the stick, or do a full reinstall, which erases it.

If you want to change a files partition that already exists, for example resize or remove it, you must do a full reinstall. A sync keeps it. FlashPossible warns you about this on the **Files** tab.

### What you see while it builds

FlashPossible asks for administrator rights. On Windows, a User Account Control prompt appears. On Linux, a polkit dialog appears. If you dismiss the prompt, nothing is written.

A status panel at the bottom shows a progress bar, a log and these steps:

**Elevate**, **Validate disk**, **Install Ventoy**, **Mount partition**, **Copy images**, **Persistence**, **Write config**, **Files partition**, **Flush**, **Done**.

Copying big images takes a while. Do not unplug the drive or close the computer. You cannot update FlashPossible while a drive is being written.

When it ends, the panel shows **Done**. On Windows, safely eject the drive before you remove it. On Linux the message is **the stick is ready**. Select the **✕** to close the panel.

If a step fails, the panel shows the error. See [Troubleshooting](Troubleshooting).

## Dry run

**Dry run** walks through every step and shows the progress and log, but writes nothing to any disk. It still asks for administrator approval, and it checks that the drive is valid and big enough. Use it to see what a build will do. It writes nothing, so it does not produce a bootable drive.

## Internal disks

You can build onto an SSD or NVMe enclosure, which FlashPossible sees as an internal disk. This is more dangerous than a USB stick because an internal disk may hold your files or another operating system.

1. Tick the **internal disks** checkbox in the toolbar.
2. Choose the disk. It is marked **(internal)**, and its card shows an **internal disk** badge.
3. Build as usual. You still have to type the disk's name to confirm.

Double-check the disk's model and size before you confirm. FlashPossible never lists the disk running your operating system as a target, but it cannot know which of your other disks hold data you need.

If you start a **Dry run** on an internal disk, FlashPossible asks **Internal disk** first.

## If an update offers to erase instead

To update a stick, FlashPossible must see its Ventoy data partition mounted. If it cannot, it treats the drive as blank and shows the erase dialog straight away. If you expected the **Update this stick?** dialog, select **Cancel**, unplug the stick and plug it in again so it mounts, then select **Create USB** again.

## Next

- [Persistence and Files](Persistence-and-Files)
- [Boot Menu](Boot-Menu)
