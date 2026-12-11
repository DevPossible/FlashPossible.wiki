# Windows Images

This page covers getting Windows setup media onto a drive, and the two Windows-specific options in FlashPossible.

FlashPossible puts Windows images on the stick like any other image. Ventoy does the booting. FlashPossible has no separate Windows-to-Go builder. It can place `.vhd`, `.vhdx` and `.wim` files, which Ventoy can start, on a drive alongside everything else.

## Get a Windows image

In **Browse**, open **Desktop** then **Windows**, or **Server** then **Windows**. The catalog includes:

| Entry | How FlashPossible gets it |
|-------|---------------------------|
| **Windows 11** | Downloaded from Microsoft when you fetch it. Microsoft issues a temporary download link for each request, and FlashPossible asks for one on your computer. No account is needed |
| **Windows 11 Enterprise (eval)** | A 90-day evaluation ISO, downloaded directly from Microsoft |
| **Windows Server 2025 (eval)** | A 180-day evaluation ISO, downloaded directly from Microsoft |

Windows images are several gigabytes, so the download takes a while.

### When the Windows 11 download fails

Microsoft limits automated downloads. You may see a message that Microsoft's bot protection rejected the request, that a download link could not be created, or that Microsoft refused because of a limit. In that case:

1. Get the ISO yourself from [Microsoft's Windows 11 download page](https://www.microsoft.com/software-download/windows11).
2. Add it with **+ Local image…**. See [Your Own Images](Your-Own-Images).

If the message mentions a DNS ad-blocker such as Pi-hole, allow `vlscppe.microsoft.com` and try again. If it says you hit a rate limit, try again the next day.

## Windows options

Two options change how Windows setup behaves when it starts from your stick. Both are written into the drive's boot configuration.

| Option | Where | Default | What it does |
|--------|-------|---------|--------------|
| **Bypass Windows 11 hardware checks** | **Settings** tab | On | Lets Windows 11 setup run on computers that fail its hardware checks |
| **Skip the Windows 11 online-account requirement** | **Customize** tab, under **Windows setup** | Off | Skips the step that asks you to sign in with an online account |

Turn on only what you need. Both options affect every Windows 11 image on the stick. Neither option is a licence for Windows. You still need a valid licence to use it.

The **Skip the Windows 11 online-account requirement** option is available in the free edition. See [Free and Licensed](Free-and-Licensed).

## Boot modes

When you pick an image in the boot menu, Ventoy normally shows a submenu of boot modes, such as normal mode and memdisk mode. To start the selected image directly, tick **Boot the selected image directly (skip Ventoy's boot-mode submenu)** on the **Menu** tab. See [Boot Menu](Boot-Menu).

To build the drive itself, see [Creating a Drive](Creating-a-Drive).
