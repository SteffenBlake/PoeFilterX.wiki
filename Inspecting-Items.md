# Inspecting Items

The item inspector shows which filter block matches an item and which styles determine its appearance.

# In VS Code

Open your project and run **PoeFilterX: Inspect Item** from the Command Palette.

Hover an item in Path of Exile and press Ctrl+C, then paste its text into the inspector.

Choose **Path of Exile 1** or **Path of Exile 2**, set the area level, and click **Check Item**.

The preview shows the item's label and minimap icon. The results show the matching block, inherited rules, and contributing styles. Click a source location to open its declaration.

<img width="1316" height="723" alt="image" src="https://github.com/user-attachments/assets/82157d1a-7131-4091-b995-fd70bb07b26f" />

# Item Properties

Some conditions require information beyond the copied item text.

If the inspector asks for modifier information, copy the item with Ctrl+Alt+C and try again. Use **Item properties** to supply other values needed by your rules.

Set the area level to the level of the zone where the item drops, since `AreaLevel` conditions use that value.

# From a Terminal

Run `poefilterx check` in your project directory. Paste the copied item text, then press Enter on an empty line.

To read an item saved in a text file, use `poefilterx check --item-file item.txt`.

For PoE 2, add `--game Poe2`. Set the drop zone with `--area-level`, for example `poefilterx check --game Poe2 --area-level 80`.

Supply additional properties with `--fact`, for example `--fact BaseArmour=100`.

Supply compiler variables with `--define`, for example `--define League=SSF`.

See [[Check|Commands#check]] for the command's options.
