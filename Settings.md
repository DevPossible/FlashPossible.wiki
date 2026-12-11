# Settings

This page covers the app-wide **Settings** dialog (license and image folder), the **About** dialog, and where FlashPossible keeps its files.

Settings that belong to one drive, such as the filesystem and boot menu, are in the **USB project** panel. They are saved with each project. See [Creating a Drive](Creating-a-Drive) and [Boot Menu](Boot-Menu).

## Open Settings

Select the gear icon at the right end of the toolbar (its tooltip is **App settings**). The dialog is called **Settings** and has two parts: **License** and **Image folder**.

### License

This part shows whether you are on the free edition or have a license, and lets you activate a key. It is covered in [Free and Licensed](Free-and-Licensed).

### Image folder

The **Image folder** is where downloaded boot images are kept and where FlashPossible looks for them. The dialog shows the current path, how many files it holds and their total size. It adds **default location** when you have not changed it.

The defaults are:

- Windows: `C:\ProgramData\FlashPossible\ImageCache`
- Linux: `~/.local/share/flashpossible/imagecache`

To use another folder, for example on a larger drive:

1. Select **Change…** and choose a folder. You can create a new one in the picker.
2. If the current folder holds images, the **Bring your images?** question appears. It shows the **From** and **To** paths. Choose:
   - **Copy** to copy the images to the new folder and keep the old ones.
   - **Move** to move them, which frees the old folder.
   - **Leave them** to switch without transferring. FlashPossible will not see the old images until you switch back.
   - **Cancel** to stop.
3. A progress bar shows the transfer. **Stop transfer** cancels it. Files already transferred stay in the new folder, and the image folder stays where it was. Changing again skips them.

Images already in the new folder with the same size are kept. If a transfer fails, the image folder is unchanged.

**Use default** switches back to the default location the same way.

You cannot change the folder while a download is running. The dialog says **Wait for downloads to finish before changing the image folder.**

## The About dialog

Select the round "i" button near the top right (**About FlashPossible**). The dialog shows:

- The version number, and whether a newer version is available, with an **Update…** button. See [Installing](Installing).
- **Product page** and **FlashPossible on GitHub** buttons. The GitHub page holds the downloads and release notes.
- The support address, support@devpossible.com, and an **Email support** button that opens a message in your mail program.
- **Third-party licenses and source code**, which lists the notices for the open-source parts of FlashPossible. To export the full set, run this in a terminal (on Windows use `flashpossible.exe`):

```bash
flashpossible --export-licenses <new-folder>
```

The folder must not exist yet.

The round "?" button next to it, **FlashPossible help**, opens this wiki.

## Where FlashPossible keeps its files

| What | Windows | Linux |
|------|---------|-------|
| Downloaded images | `C:\ProgramData\FlashPossible\ImageCache` (or the folder you chose) | `~/.local/share/flashpossible/imagecache` (or the folder you chose) |
| Ventoy and other helper files | `C:\ProgramData\FlashPossible\Tools` | `~/.local/share/flashpossible/Tools` |
| Saved projects | `%AppData%\flashpossible\projects` | `~/.config/flashpossible/projects` |
| App settings and license record | `%AppData%\flashpossible` | `~/.config/flashpossible` |

If `XDG_DATA_HOME` is set on Linux, FlashPossible uses it in place of `~/.local/share`.

The license record in the settings folder is private to your computer. Do not copy it to anyone.
