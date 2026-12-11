# Persistence and Files

This page explains persistent storage, which lets a live Linux image keep your changes between boots, and the files partition, a separate area of the stick for your own files.

## Persistent storage

A live image normally forgets everything when you shut down. With persistence, the image saves settings, installed programs and files to a file on the stick, and loads them next time.

Not every image supports it. It is meant for live Linux images. In the catalog, images that support persistence carry a **persistence** badge on their details page.

### Turn it on

1. Add the image to your project.
2. On the **Content** tab, tick **persistence** on that image.
3. Choose a size from the first list that appears: **256 MB**, **512 MB**, **1 GB**, **2 GB** or **4 GB**. The default is 4 GB, or 2 GB if the drive's filesystem is FAT32.
4. Check the type, described next.

The persistence file takes space on the stick, on top of the image. The space panel counts it under **Selected**.

### The persistence type

Each distribution looks for a particular label when it boots. FlashPossible picks the right one for well-known images:

| Type | Used by |
|------|---------|
| `casper-rw` | Ubuntu and its flavours (Kubuntu, Xubuntu, Lubuntu), Linux Mint, elementary OS, Zorin |
| `persistence` | Kali, Debian live and Clonezilla |
| `MX-Persist` | MX Linux |
| `vtoycow` | Arch Linux, Fedora Workstation and Fedora KDE |

If FlashPossible knows the type, you do not need to do anything. If it does not, a second list shows **Choose type…**. Pick the type your distribution uses. The build refuses to start until you choose one, with the message **Choose a persistence type for** the image name.

Two images need a step on the booted system:

- **Kali:** choose "Live USB Persistence" in Kali's boot menu to use it.
- **Fedora:** add `selinux=0` to its boot options to use it.

FlashPossible shows these notes next to the image.

### What FlashPossible does

When it builds the stick, FlashPossible copies a ready-made persistence file into the `ventoy` folder and sets the boot menu so the image uses it automatically. The files come from Ventoy's own release. FlashPossible downloads them the first time you need one, so that build needs an internet connection. It checks the download against a known checksum.

### Updating a stick keeps your data

An update (**Sync**) never replaces a persistence file that already exists. If you rebuild with **Erase & create**, everything on the stick is erased, including saved persistence data.

When an image in the project is updated to a new version, the new version gets a new persistence file. Your saved data stays on the stick with the old one.

### Limits

- FAT32 cannot hold a 4 GB persistence file. Choose a smaller size or a different filesystem.
- The size list stops at 4 GB.

## The files partition

A files partition is a second area at the end of the stick for your own documents and other files. It appears as a normal drive on your computer, so you can use the stick for storage as well as for booting.

> **Creating a files partition takes space from the drive, and a full build erases any files partition that is already there.** FlashPossible makes you type the partition's name before it erases one.

Ventoy's image partition also still mounts on your computer, because Ventoy cannot hide it completely. Keep your own files in the files partition, not on the image partition.

### Set it up

Open the **Files** tab of the **USB project** panel.

| Setting | Options |
|---------|---------|
| **Size** | **None**, or a size that doubles from about half a gigabyte up to about 1 TB. The list shows decimal units, so an 8 GiB partition reads as 8.6 GB. Sizes that do not leave room for your images are greyed out |
| **Label** | Up to 11 characters. The default is `DATA` |
| **Format** | **exFAT (portable, recommended)**, **NTFS (Windows)** or **FAT32 (4 GB file limit)** |

exFAT works on Windows, macOS and current Linux. A FAT32 files partition can be at most 32 GB.

You can also set the size when you build. The **Erase and build this USB?** dialog has a **Create a separate files partition at the end of the disk** option with a size in GB. If you set the partition on the **Files** tab instead, the dialog shows what you chose.

### An existing stick

The files partition cannot be resized, reformatted or removed once it exists. The only way to change it is a **Full reinstall (erase)**, which erases the whole stick, including every file on that partition. Copy your files off first. The **Files** tab warns you when the selected stick already has one, and offers a **Keep the existing** button for the partition's size, which matches your setting to the stick so an update changes nothing.

To add a files partition to a stick that has none, the stick needs unused space at the end. Set a size on the **Files** tab and select **Create USB**. Then choose **Add files partition** in the update dialog. If there is no unused space, you must do a full reinstall. On Windows, a stick whose image partition has no reserved space cannot be shrunk to make room. Build it again with a files partition to get one.

If the files partition cannot be created, the build still finishes and the stick still boots. The log says **Files partition not created** and why.

See [Creating a Drive](Creating-a-Drive) for the full flow.
