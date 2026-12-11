# Boot Menu

This page explains how to change what the boot menu shows when you start a computer from your drive: entry titles, descriptions, sections, order, language, background, colours and resolution.

Two tabs in the **USB project** panel control the menu: **Menu** (what entries say and where they are) and **Customize** (how the menu looks). A few settings need a license. They are marked **(licensed)** below. See [Free and Licensed](Free-and-Licensed).

The menu is the one Ventoy shows. FlashPossible writes its configuration when it builds or updates the drive.

## Preview the menu

Select **Preview Menu** on the **Menu** or **Customize** tab. A window shows an approximate version of the boot menu with your entries, titles, descriptions, background, colours and resolution, the auto-boot countdown, and the sections of tree view. Use the keys in [Keyboard Shortcuts](Keyboard-Shortcuts) to move around. The preview is approximate. The real menu appears when you boot the stick.

## The Menu tab

### Menu-wide settings

| Setting | Options |
|---------|---------|
| **Menu style** | **List** (a flat list) or **Tree view** (sections as folders) |
| **Auto-boot after (s)** | A number of seconds, from 0 to 86400. **0** waits for you to choose |
| **Default boot entry** | **None — wait on the menu**, or one of your images, which starts highlighted |
| **Boot the selected image directly (skip Ventoy's boot-mode submenu)** | Tick to skip the extra boot-mode choice |

Only images in your project appear in the menu. Anything else you copy onto the stick yourself is still reachable by pressing **F2** (Browse) in the boot menu.

### Entries

The **Entries** list has one row per image, with these fields:

| Field | What it does |
|-------|--------------|
| **Title** | The name shown in the menu. By default it is the image's name. The **↺** button restores the default |
| **Description** | An optional one-line description shown under the menu |
| **Menu** | A section to put the entry in. Leave it empty for the top level |

FlashPossible fills in a short description for many well-known images when you add them, such as "Popular, beginner-friendly desktop Linux". Edit or clear it as you like. If you have older projects with empty descriptions, a **Fill N presets** button on the **Menu** tab adds the presets back.

The **No description** checkbox and the **Menu** list above the entries filter what you see, so you can find entries that are missing a description or belong to a section.

### Sections

Type a name in an entry's **Menu** field to move it into that section, or to create a new one. Entries are copied into a folder with that name on the stick. The characters `< > : " / \ | ? *` are replaced with an underscore.

In **Tree view**, sections show as folders you open. In **List** view, the sections do not appear in the boot menu, but the folders still exist on the stick.

Each section on the **Menu** tab has:

- A collapse button to hide its entries while you work.
- **▲** and **▼** buttons to move the section.
- A name box. Rename a section by editing it. Typing another section's name merges the two. Leaving it empty moves the section's entries to the top level.

### Order

Use the **▲** and **▼** buttons on each entry to move it. The boot menu follows the order you set.

The buttons are disabled while a filter is active (clear the filters to reorder). Ventoy also cannot follow a custom order when a file or section name has spaces or non-English characters. The tab then warns you and says how many paths cause it. The menu then sorts alphabetically and shows every image. Remove the spaces or special characters from the file or section name to use your order.

### Menu language

Under **Customize**, **Menu language** sets the language of Ventoy's own menu text. English is the default. It also offers Arabic, Bengali, Chinese (Simplified and Traditional), Croatian, Czech, French, Georgian, German, Greek, Hindi, Hungarian, Indonesian, Italian, Japanese, Korean, Luganda, Persian, Polish, Portuguese (Brazil and Portugal), Russian, Serbian, Slovenian, Spanish, Tamil, Turkish, Ukrainian and Vietnamese. This setting is free.

## The Customize tab (licensed)

Everything here that changes how the menu looks needs a license, except **Menu language** and the Windows option. In the free edition those controls are disabled and a banner says **Backgrounds, colors, resolution and text mode need a license**. If a project already has a custom look, **Use default look** resets it.

### Background (licensed)

1. Select **Choose image…** (or **Change image…**).
2. Pick a PNG or JPEG file, up to 32 MB.
3. Select **Preview Menu** to check it. **Remove** clears the image.

For the sharpest result, use an image that matches the **Menu resolution** below. FlashPossible converts the image for the boot menu when it writes the drive. If the file is missing, too big or not a readable image, the build stops with a message before it touches the drive.

### Colours (licensed)

| Colour | What it changes |
|--------|-----------------|
| **Menu text** | Entry text. Default white |
| **Selection bar** | The highlight on the selected entry. Default a light blue |
| **Version and hotkey line** | The line of hotkeys at the bottom, such as "F1 Help". Default blue |

Select the **↺** button next to a colour to go back to the default. Descriptions use your menu text colour when you set one.

### Display (licensed)

| Setting | Options |
|---------|---------|
| **Menu resolution** | **Default (1024×768)**, **Highest available**, or 1280×720, 1366×768, 1600×900, 1920×1080, 2560×1440 |
| **Display mode** | **Graphical (default)**, or **Text — no image, for picky firmware** |

Use text mode if the graphical menu does not show or is unusable on a particular computer. Text mode ignores the background image.

## Free edition summary

Free: titles, descriptions, sections, order, menu style, auto-boot, default entry, boot-mode submenu, menu language and the Windows options.

Licensed: background image, colours, resolution and text mode.

If you try to build with a custom look in the free edition, FlashPossible stops before writing and shows the **Upgrade FlashPossible** dialog. Selecting **Use default look** on the **Customize** tab removes the custom settings.
