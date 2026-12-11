# Your Own Images

This page explains how to put an image you already have on a drive, instead of one from the catalog.

Use this for images the catalog cannot download for you, such as a Windows ISO from your organisation's licence portal, a vendor image behind a sign-in, or a tool you built yourself.

## Add a local image

1. Open the **USB project** panel and stay on the **Content** tab.
2. Select **+ Local image…**.
3. In the file picker, choose your file. The default filter is **Boot images**, which shows `.iso`, `.wim`, `.img`, `.vhd`, `.vhdx` and `.efi` files. Switch to **All files** if yours has another extension.

The image appears in your project with a **local** badge. FlashPossible reads its size from the file and works out the format from the extension. A file with an unrecognised extension is treated as an ISO.

If you pick a file that is already in the project, nothing changes.

## What happens to the file

FlashPossible does not copy the file into its image folder. It reads it from where it is when you build the drive, so keep it in place until you have built. If the file is moved or deleted, the build stops with an **image missing** message before it touches the drive.

The project remembers the file's location. If you open the project on another computer, add the image again.

## Files in the image folder

If you copy an image into FlashPossible's image folder, it shows up on the **Local Library** tab of the catalog as **Local file in the image cache, not in the catalog**. Select **+ Add** to put it in your project. See [Image Catalog](Image-Catalog) and [Settings](Settings) for the folder location.

## Use your own image with persistence

Local images can have persistent storage too. FlashPossible suggests the right persistence type from the file name for well-known live images (Ubuntu and its flavours, Linux Mint, elementary OS, Zorin, MX Linux, Kali, Clonezilla, Arch and Fedora live images). For other files, choose the type yourself. See [Persistence and Files](Persistence-and-Files).

## Customise how it appears in the boot menu

Your image shows in the boot menu under its file name. Give it a readable title, a description and a section on the **Menu** tab. See [Boot Menu](Boot-Menu).

## Free edition

Local images count toward the free edition's limit of 3 images per drive. See [Free and Licensed](Free-and-Licensed).
