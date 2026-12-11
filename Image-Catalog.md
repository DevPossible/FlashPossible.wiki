# Image Catalog

This page explains how to browse the catalog, download images, manage the local library and keep images up to date.

## Where the catalog comes from

FlashPossible builds its catalog from several sources: official release feeds for some distributions, release information that it reads from vendor download sites, an operating-system information database, and a built-in list. The built-in list means the catalog still works when you are offline. Some entries, such as certain Windows editions and products that need a vendor sign-in, have no automatic download.

To re-query every source, select the **↻** button in the **Browse** panel header. A message at the top of the window reports the result, for example how many sources answered and which were unavailable. If the refresh fails, FlashPossible keeps using the built-in copy.

### New distributions

In the background, FlashPossible also looks for distributions the catalog does not list. While it runs, the top bar shows **Checking for new distros…**. When it finds some, a message such as **Found 2 new distros** lists them. This runs on first start and when you refresh the catalog.

These entries are unverified. They have no published checksum, and their cards show a warning mark with the tip **No checksum is available to verify this image**. Their details page shows the badge **no checksum**. Use them if you trust the source.

On Windows, this scan may download a small helper (MinGit) from its official release if Git is not installed. This needs an internet connection.

## Browse by category

The **Browse** panel on the left groups images by what you want the stick for:

- **Desktop**, with Windows, Linux (split into Debian, Red Hat, Arch and SUSE families) and Proxmox
- **Gaming**
- **Server**
- **Container Servers**
- **Network Appliances**
- **NAS**
- **Home Server**
- **Android / Mobile**
- **SBC**
- **Utilities**
- **Security**

Only categories that hold images appear. Numbers show how many images each holds. Select a category to filter the catalog. **All items** shows everything.

Two checkboxes at the bottom of the panel change what is listed:

- **show legacy releases** includes end-of-life releases that are no longer maintained.
- **show hidden (N)** appears when you have hidden images. See below.

## The catalog tabs

| Tab | Shows |
|-----|-------|
| **Everything** | Every image in the chosen category |
| **Local Library** | Images already on your computer, plus files in the image folder the catalog does not list |
| **Needs Updates** | Images where only an older version is on your computer |
| **Downloading** | Downloads that are running, paused or failed |

Use the search box above the cards to search names, descriptions, tags and features.

Each card shows the name, a short description, the version and the size. A filled dot means the image is on your computer. A coloured dot marks an older version.

## Details page

Select a card to open its details page. It offers:

- **+ Add to project**, or **Added to project** once it is in your project
- **⭳ Download**, or **⭳ Update to** a newer version
- **Delete from library**, which removes the downloaded file
- **Hide** and **Unhide**
- **Website ↗**, which opens the vendor's page
- **Open folder** (with a folder icon), which opens the folder that holds the image

The page lists facts such as version, size, where the image is on disk, format, architecture, the source and the SHA-256 checksum. Badges can say **persistence** (the image supports [persistent storage](Persistence-and-Files)), **no checksum**, **manual download** and **update available**.

Select **← Back** or press **Esc** to return to the list.

## Download images

Select **+ Add** on a card and answer **Download now**, or select **⭳ Download** on the details page. Select **Fetch N missing** in the **USB project** panel to download everything your project needs.

FlashPossible checks the SHA-256 checksum of each download when one is published. A mismatch fails the download. It saves the file under a temporary name until it is complete and checked, so the library never holds a half-finished image.

Every download has these controls:

- **Pause** stops it and keeps what is downloaded. **Resume** carries on, even after you restart the app.
- **Cancel** stops it and deletes what is downloaded so far. The app asks you to confirm.
- **Retry** appears after a failure.
- **Pause all** and **Cancel all** on the **Downloading** tab act on every download.

Most images download over HTTPS. Some download through BitTorrent. Those show a warning: BitTorrent connects directly to other people's computers, so security software may report blocked connections, sometimes labelled as a trojan. These alerts are usually about another computer's address, not FlashPossible or the image. You do not need to allow them. The download carries on through other peers.

### Images with a manual download

Some entries cannot be downloaded automatically, for example products that need an account or a licence. They carry the badge **manual download** and show **Manual download** instead of a size. Open the **Website ↗** link, download the file yourself, then add it with **+ Local image…**. See [Your Own Images](Your-Own-Images).

For Windows, see also [Windows Images](Windows-Images).

## The local library and the image folder

Downloaded images live in the image folder. By default it is:

- Windows: `C:\ProgramData\FlashPossible\ImageCache`
- Linux: `~/.local/share/flashpossible/imagecache`

Inside, files sit in one folder per category. To use a different folder, for example on a bigger disk, see [Settings](Settings).

The **Local Library** tab lists what is there. A file you copy into the image folder that the catalog does not list shows as a **Local file in the image cache, not in the catalog** card, and you can add it to a project from there. Select **Delete** on a card to remove a file from the folder. The app asks you to confirm first.

## Hide images you do not want

Select **Hide** on a card to stop seeing it. FlashPossible remembers this on your computer. Hidden images that are downloaded or downloading still show until you delete them. To bring hidden images back, tick **show hidden (N)** and select **Unhide**.

## Image updates

A project can hold an image that is now out of date: the catalog has a newer release, or only an older file is on your computer. When that happens:

- The image shows a badge such as `24.04 → 24.10`.
- The **Content** tab shows a banner such as **1 image has an update**, with **Update all**.
- Each image has its own **Update** button.
- The **Needs Updates** catalog tab lists images with only an older file on your computer. Select **Update** on a card to fetch the new one.

Updating switches the project to the latest release and downloads it if needed. The older file stays in your library until you delete it. Images with no automatic download are not offered an update.

If the image has [persistence](Persistence-and-Files), a new version starts a new persistence file. Saved data stays on the stick with the old one.

To put the new version on a drive, update the stick. See [Creating a Drive](Creating-a-Drive).
