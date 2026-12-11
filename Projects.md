# Projects

This page covers how to save, reopen, rename and delete drive projects, and how to import a project from a stick you already have.

A project is the plan for one drive: the images, their menu settings, persistence choices, the files partition and the drive options. A project does not need a USB drive. You can build and save one with no stick plugged in, then choose a drive when you are ready to write it.

## The project controls

The toolbar has these project controls on the left:

| Control | What it does |
|---------|--------------|
| New project icon | Starts an empty project |
| Save project icon | Saves the project. It changes appearance when there are unsaved changes |
| **Project** list | Switches to another saved project |

The **☰** button in the **USB project** panel opens a menu with **New project**, **Rename…**, **Save**, **Save as…** and **Delete**.

A project you have not saved yet shows in the **Project** list as its name followed by **(not saved)**. New projects are called **Untitled project**.

## Save a project

Select the save icon in the toolbar, or **Save** in the **☰** menu.

- **Rename…** changes the project name. If the project was already saved, the new name is saved right away. You can also edit the name on the **Settings** tab of the **USB project** panel.
- **Save as…** saves a copy under a new name. The suggested name is the current one followed by **copy**. Use it to make variations of the same drive, such as a lighter stick for a small drive.

A saved project keeps its images, titles, descriptions, sections, order, persistence choices, the files partition setting, the planned stick size and the menu look.

Projects are stored on your computer, in a `projects` folder inside FlashPossible's settings folder:

- Windows: `%AppData%\flashpossible\projects`
- Linux: `~/.config/flashpossible/projects`

## Open a project

Choose the project from the **Project** list. The last project you used reopens when you start the app.

If you have unsaved changes, FlashPossible asks **Save changes to "name"?** with **Save** and **Don't save**.

When you close the window with unsaved changes, the **Unsaved changes** dialog offers **Save**, **Don't save** and **Cancel**.

## Delete a project

Choose **Delete** in the **☰** menu, then confirm **Delete project?**. This cannot be undone. Deleting a project does not delete downloaded images or change any drive you built from it.

## Import a project from a stick

When you choose a **Target** drive that already holds a Ventoy setup, an **Existing Ventoy stick** dialog opens.

- With an empty project, select **Import** to read the stick's contents into a new project.
- With a project in progress, choose **Import drive's project** to replace it, or **Keep mine**. FlashPossible offers to save the current project first.

If FlashPossible built the stick, it reads back the exact plan it saved on the drive. For other Ventoy sticks, it works out the images and menu settings from the files and Ventoy's configuration. It also detects a separate files partition.

The imported project is named after the drive, in the form `Imported (drive name)`, and is unsaved until you save it.

Importing changes nothing on the drive. Be careful before you rebuild from an imported project, because a full rebuild erases the stick:

- Catalog images are taken from your image folder when you build, so download any that are missing first.
- Images with no catalog entry (your own files, or images on a stick FlashPossible did not make) point at the files on the stick itself. A full rebuild erases them. Copy those files to your computer first and re-add them with **+ Local image…**.

## Next

[Creating a Drive](Creating-a-Drive)
