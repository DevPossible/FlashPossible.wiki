# Getting Started

This page walks you through the first run, the Ventoy download and building your first multi-boot drive.

> **Building a drive erases it.** Use a spare USB stick, or back up what is on the one you use.

## The window

FlashPossible has three panels under a toolbar.

| Panel | What it does |
|-------|--------------|
| **Browse** (left) | Categories of images, such as Desktop, Server and Utilities |
| Catalog (middle) | The images in the chosen category, with tabs **Everything**, **Local Library**, **Needs Updates** and **Downloading** |
| **USB project** (right) | The list of images that will go on your drive, plus drive settings |

The toolbar holds the project controls, the **Target** drive list, and the **Dry run** and **Create USB** buttons. You can drag the dividers between panels to resize them. Double-click a divider to reset it.

## 1. Download Ventoy

FlashPossible needs the official Ventoy release to build a drive. It does not ship with it.

The first time you start the app, the toolbar shows **Ventoy required to write sticks** and a **Download Ventoy** button with the version number. Select it and wait for the download to finish. You need an internet connection. FlashPossible checks the download against a known checksum.

You can browse the catalog, collect images and save projects before you download Ventoy. Only the drive list and writing need it. Until Ventoy is installed, the **Target** list stays empty.

When a newer Ventoy release is available, an **Update Ventoy** button appears in the toolbar. FlashPossible also fetches the newer release for you before it writes a drive.

## 2. Choose your images

1. In **Browse**, pick a category, or **All items**.
2. Select **+ Add** on an image card. Select the card itself to open its details page first.
3. If the image is not on your computer yet, a **Download this image?** question appears. Select **Download now**, or **Later** to fetch it afterwards.

You can also add a file you already have. See [Your Own Images](Your-Own-Images).

Added images appear in the **USB project** panel on the **Content** tab. The free edition puts up to 3 images on a drive. See [Free and Licensed](Free-and-Licensed).

For how the catalog works, see [Image Catalog](Image-Catalog).

## 3. Make sure every image is downloaded

Open the **Downloading** tab to watch progress. A project with images missing from your computer shows **Fetch N missing** on the **Content** tab. Select it to download them all.

**Create USB** stays disabled until every image is on your computer and no download is running.

## 4. Plug in a drive and select it

1. Plug in your USB drive.
2. In the toolbar, open the **Target** list and choose your drive. The list shows the model and size. FlashPossible rescans for drives every few seconds. The **↻** button rescans at once.

Internal disks are hidden by default. See [Creating a Drive](Creating-a-Drive) if you want to build onto an SSD or NVMe enclosure.

If the drive already holds a Ventoy setup, FlashPossible offers to import it as a project. See [Projects](Projects).

## 5. Create the drive

1. Select **Create USB**.
2. On a blank drive, the **Erase and build this USB?** dialog opens. Read the drive name and size.
3. Type the drive's name exactly as shown to confirm.
4. Select **Erase & create**, and approve the administrator prompt (Windows asks for approval; Linux asks through polkit).

A progress bar and step list show the build. When it finishes the panel reads **Done**. On Windows, safely eject the drive before you remove it.

Then boot a computer from the stick. Choose the USB drive in the computer's boot menu. The Ventoy menu lists your images.

If you want to try the steps without touching a disk first, use **Dry run**. It simulates the build and writes nothing.

## 6. Save your project

Select the save icon in the toolbar to keep your image list for later. See [Projects](Projects).

## Next steps

- Keep data between boots: [Persistence and Files](Persistence-and-Files)
- Change what the boot menu shows: [Boot Menu](Boot-Menu)
- Something wrong: [Troubleshooting](Troubleshooting)
