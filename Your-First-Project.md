Alright, PoeFilterX is installed. Let's make our first filter!

# Before you get started

Install the PoeFilterX extension for VS Code to follow along. Terminal commands are included too, if you're using the command line tool.

See here: [[Installation|Installation]]

# The Basics

A PoeFilterX project is effectively composed of three types of files. 

`.filterx` files, which handle the filtering logic nearly the same as GGG's `.filter` file, with a few advanced tweaks that make all the world of a differenc. 

`.fss` files which are "Filter Style Sheets", and those ones handle all the "how does it look" logic like font size, color, background color, alert sounds, light pillars, etc.

`.json` files which can hold variables for you to load into and consume from in the project (largely used for when you want to add in handy shorthands, re-usable chunks of code, or dynamic filtering that can change)

`Filterx` -> What gets shown and what doesnt

`Style Sheet` -> How does it look/sound

`json` -> Variables (Optional)

# Initialization

Open the Command Palette in VS Code and run **PoeFilterX: Initialize Project**. Enter `My First Filter` as the project name, then choose the directory where you want to create it.

From a terminal, you can do the same thing with `poefilterx init --name "My First Filter"`.

Open the new `my-first-filter` folder in VS Code. Inside you'll find `entrypoint.filterx` and `my-first-filter.fss`.

Replace their contents with the examples below and save both files.

`entrypoint.filterx`:
```
using my-first-filter.fss;

Style hidden;
{
    Rarity Rare;
    Identified True;
    Class "Body Armours" "Helmets" "Gloves" "Boots";
    Style gear high-value;
    {
        ItemLevel < 60;
        Style med-value;
    }
}
```

`my-first-filter.fss`:
```
hidden {
    show: false;
    bg-color: 150 200 200 200;
}
med-value {
    show: true;
    bg-color: 255 255 119 255;
    icon-size: 1;
    icon-color: Yellow;
}
high-value {
    show: true;
    bg-color: 255 255 255 255;
    icon-size: 2;
    icon-color: Red;
}
gear {
    icon-shape: Diamond;
}
```

Open the Command Palette and run **PoeFilterX: Build**.

From a terminal opened in the `my-first-filter` folder, run `poefilterx`.

This builds `entrypoint.filterx` into `entrypoint.filter` in the same directory.

If you open that new .filter file up, you should see the following:

```
Show
	ItemLevel < 60
	Rarity = Rare
	Class = "Body Armours" "Helmets" "Gloves" "Boots"
	Identified True
	SetBackgroundColor 255 255 255 255
	MinimapIcon 2 Red Diamond

Show
	Rarity = Rare
	Class = "Body Armours" "Helmets" "Gloves" "Boots"
	Identified True
	SetBackgroundColor 255 255 255 255
	MinimapIcon 2 Red Diamond

Hide
	SetBackgroundColor 150 200 200 200

```

And sure enough, this `.filter` file can be loaded up into Path of Exile just like any other and it will work, awesome!

# So how did that work?

It might be a good idea to familiarize yourself with [[poewiki's documentation|https://www.poewiki.net/wiki/Guide:Item_filter_guide]] on `.filter` functionality as an initial foundation. We'll wait while you go do that real quick.

...

Aight, so now that you understand the basics, let's crack into what PoeFilterX brings to the table that really changes the game. Let's take a look at that example `.filterx` block over in the [[Code Guide|Code-Guide]]

