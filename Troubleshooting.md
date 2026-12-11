# Troubleshooting

This page lists common problems, the messages FlashPossible shows for them, and how to get help.

> **A full build erases the drive.** If something goes wrong partway through a build, the drive may be left half-built. Run **Create USB** again to rebuild it. Anything that was on it before is already gone.

## Installing and starting

### The window is blank or will not open (Windows)

FlashPossible draws its window with Microsoft's WebView2 runtime. Windows 11 includes it. On Windows 10 the installer fetches it, which needs an internet connection. If it failed, connect to the internet and run the installer again. See [Installing](Installing).

### The app will not start or install (Linux)

The packages need GTK 4 and WebKitGTK 6.0. Ubuntu 24.04 or later and Debian 13 or later have them. On Fedora and other RPM systems, install both libraries first. Only 64-bit x86 computers are supported.

## Drives

### My drive does not appear in the Target list

- If the toolbar shows **Ventoy required to write sticks**, select **Download Ventoy**. The list stays empty until Ventoy is installed.
- Select **↻** to rescan.
- If the list says **— no removable drives —**, tick **internal disks** only if you really mean to use an SSD or NVMe disk. See [Creating a Drive](Creating-a-Drive).
- A drive marked **(system disk)** hosts your operating system. FlashPossible will not use it.
- Unplug the drive, wait a few seconds, and plug it in again.

### Create USB is greyed out

Hover over the button. It says why:

- **Fetch every image first**: download the missing images. Select **Fetch N missing** on the **Content** tab.
- **Wait for downloads to finish**: a download is still running.
- **This project doesn't fit on the drive**: remove images, reduce persistence or the files partition, or use a bigger drive.
- You have not chosen a **Target** drive, or the project has no images.

### The update dialog did not appear and it offers to erase

FlashPossible could not see the stick's data partition. Select **Cancel**, unplug the stick and plug it in again, and try again. See [Creating a Drive](Creating-a-Drive).

### "Not enough free space to add these images"

An update needs room for the images it adds. Remove images from the stick yourself, or do a full reinstall, which erases it.

### "hosts the running operating system; refusing"

You picked the disk that runs your operating system. Pick your USB drive.

### The build says an image is missing

**image missing** or **has no local image** means a file FlashPossible needs is gone, for example a local file you moved. Re-add it, or download it again, then try again.

## Administrator approval

FlashPossible needs administrator rights to write to a drive.

- **Windows:** a User Account Control prompt appears. Select **Yes**. If you dismiss it, FlashPossible reports that elevation was cancelled by the user and writes nothing. Run **Create USB** again.
- **Linux:** a polkit password dialog appears. If you see **pkexec not found**, install polkit (the `polkit` package, or `policykit-1` on older Debian systems) and try again. Run FlashPossible as your normal user, not with `sudo`.

## Ventoy

### The Ventoy download fails

The message starts with **Ventoy install failed**. Check your internet connection, and any firewall or proxy that blocks downloads. A **checksum mismatch** means the file arrived damaged or changed. Try again. If it keeps happening, email support.

### Updating the Ventoy bootloader on a stick fails

Updating an older stick runs Ventoy's own updater and checks the result. If it fails, the message names the step. Make sure the stick is not write-protected, and unplug it and plug it in again. If it still fails, a full reinstall rebuilds the stick (this erases it).

## Catalog and downloads

### "Could not refresh the catalog"

FlashPossible could not reach the online sources. It keeps using the built-in copy, so you can still work. Check your connection and try **↻** again. The notice lists sources that were unavailable.

### A download fails or says "checksum mismatch"

Select **Retry** on the image. If the checksum still does not match, the download or the published checksum is bad. Select **Cancel** to delete it, wait a while and try again. Do not use an image that does not match its checksum.

A download that says **download: ... 404 Not Found** (or another HTTP status) means the vendor moved or removed the file. Refresh the catalog and try again. If the file is still gone, download it yourself from the image's **Website ↗** page and add it with **+ Local image…**.

### The Windows 11 download is refused

See [Windows Images](Windows-Images).

### Security software warns about a download

Some images download over BitTorrent, which connects to other people's computers. Security software may flag those connections. The alert is about the other computer, not FlashPossible. See [Image Catalog](Image-Catalog).

### An image says "no checksum"

The source did not publish a checksum, so FlashPossible cannot verify the download. These are usually distributions found by the background scan. Use them if you trust the source.

### I cannot change the image folder

**Wait for downloads to finish before changing the image folder.** Pause or let the downloads finish, then try again. See [Settings](Settings).

## Free edition and license

### "free edition: up to 3 images per drive"

The free edition holds up to 3 images per drive, counting what is already on the stick. Remove images from the project, or buy a license. See [Free and Licensed](Free-and-Licensed).

### "A custom boot menu background, colors, resolution or text mode needs a license"

Select **Use default look** on the **Customize** tab, or buy a license.

### My license stopped working

Open **Settings**. It says why. If it says it cannot confirm the license, connect to the internet once. If it says the license is no longer active on this computer, check it in the customer portal and activate again.

## Persistence

### "Choose a persistence type for ..."

Open the **Content** tab, find the image and choose a type from **Choose type…**. See [Persistence and Files](Persistence-and-Files).

### "FAT32 can't hold a 4 GB persistence file"

Pick a smaller persistence size, or change the **Filesystem** on the **Settings** tab to exFAT or NTFS.

### Persistence does not work after booting

Check the type matches the distribution. For Kali, pick "Live USB Persistence" in its boot menu. For Fedora, add `selinux=0` to the boot options. Not all images support persistence.

### The persistence download fails

FlashPossible downloads Ventoy's ready-made persistence files the first time it needs one. Check your internet connection and build again.

## Files partition

### "Files partition not created"

The build finished and the stick boots, but the files partition could not be made. On Linux, the tools `parted` and the formatter for your chosen format (`mkfs.exfat`, `mkfs.ntfs` or `mkfs.vfat`) must be installed. The message includes the reason. See [Persistence and Files](Persistence-and-Files).

### Add files partition does not work

The stick needs unused space at the end. If it has none, a full reinstall is needed, which erases the stick.

### "A FAT32 file partition can be at most 32 GB"

Choose a smaller size, or choose exFAT or NTFS on the **Files** tab.

## Boot menu

### The menu is in alphabetical order, not mine

Ventoy cannot follow a custom order when a file or section name has spaces or non-English characters. The **Menu** tab says which paths cause it. Remove them. See [Boot Menu](Boot-Menu).

### My background image is refused

It must be a PNG or JPEG of at most 32 MB. If it is very large in pixels, FlashPossible refuses it as too large. Use a smaller image. See [Boot Menu](Boot-Menu).

### The boot menu does not show properly on one computer

Try **Text — no image, for picky firmware** under **Display mode**, or a lower **Menu resolution**. Both need a license.

### The computer does not boot from the stick

- Choose the USB drive in the computer's boot menu, or set USB first in its firmware settings.
- Leave **Secure Boot support** on in the project's **Settings** tab, and rebuild the stick if you turned it off.
- If the computer still refuses, Secure Boot in the firmware may be blocking Ventoy. Check Ventoy's documentation at [ventoy.net](https://www.ventoy.net/) for how to handle Secure Boot on your computer, or turn Secure Boot off in the firmware.
- Try another USB port.
- Some computers have trouble with certain images. Test the same image with another stick, or try another boot mode.

## Updating FlashPossible

If the **Update to** button fails, the dialog shows the reason and an **Open releases page** button. Download the installer from there and install it over the current one. See [Installing](Installing).

## Getting help

There is no public issue tracker. Email [support@devpossible.com](mailto:support@devpossible.com). You can also open the **About** dialog (the round "i" button at the top right) and select **Email support**.

Please include:

- The FlashPossible version, shown in the **About** dialog and next to the title.
- Your operating system and version.
- What you did, and what you expected.
- The exact message from the status panel at the bottom of the window.
- The drive's make, model and size, if the problem is with a drive.

**Never send your license key to support or post it anywhere.** Support never needs it. If you posted it by mistake, release the activation in the [customer portal](https://polar.sh/devpossible/portal) and contact support.
