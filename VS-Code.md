# Using VS Code

Open your project folder with **File > Open Folder...**.

# Creating a Project

Open the Command Palette and run **PoeFilterX: Initialize Project**. Enter a project name and choose its parent directory, then open the created folder.

See [[Your first project|Your-First-Project]] for a filter you can build and try.

# Selecting an Entrypoint

PoeFilterX discovers files named `entrypoint.filterx` or ending in `.entrypoint.filterx`.

Click the PoeFilterX entrypoint in the status bar, or run **PoeFilterX: Select Entrypoint**, to choose the filter you're working on.

Choose **Browse for an entrypoint…** to select a differently named file. Choose **Automatic discovery** to return to automatic selection.

# Building Your Filter

Save your files, then run **PoeFilterX: Build** from the Command Palette.

The resulting `.filter` file is written beside your entrypoint. Build messages appear in the terminal, and compiler errors appear in the Problems panel.

# Editing

Use completion suggestions while writing conditions, style properties, class names, and variable references.

Hover a command or property for help. Use **Go to Definition** to follow imports and style references, or **Rename Symbol** to rename a style across its references.

**Format Document** formats your filter or stylesheet. Color decorations let you inspect and edit supported color values.

# Packages

Run **PoeFilterX: Restore Packages** after adding package declarations. See [[Packages]] for the declaration syntax.

# Inspecting an Item

Run **PoeFilterX: Inspect Item** to test a copied game item against your filter. See [[Inspecting Items|Inspecting-Items]].

# Troubleshooting

If the editor selects the wrong project, run **PoeFilterX: Select Entrypoint** and choose the intended file.

If a package is awaiting restoration, run **PoeFilterX: Restore Packages**.

To restart editor support, run **PoeFilterX: Restart Language Server**.
