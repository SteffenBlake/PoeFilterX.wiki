Alright, everything is installed and you have confirmed the command `poefilterx version` outputs something reasonable. Let's make our first filter!

# Before you get started

Please ensure you have installed PoeFilterX via NPM (AKA the Toucan Way), otherwise portions of this guide won't work!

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

We can use the `init` command to quickly bootstrap a template PoeFilterX project, just point your terminal to a directory you wish to create the project folder in and execute `poefilterx init`, and it will walk you through the bootstrap process.

Once that is done, feel free to check out the files and project

Paste add following into the respective files and save them.

`main.filterx`:
```
using main.fss;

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

`main.fss`:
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

Next, open up your preferred Terminal in that location

* VS-Code - Terminal > New Terminal
* Windows - Shift+Right click inside the folder > "Open Powershell window here"

And in the terminal run the command `npm run build`, if all goes well it should auto-detect `main.filterx` and transpile it into `main.filter` in the same directory.

If you open that new .filter file up, you should see the following:

```
Show
	ItemLevel < 60
	Rarity = Rare
	Class "Body Armours" "Helmets" "Gloves" "Boots"
	Identified True
	SetBackgroundColor 255 255 255 255
	MinimapIcon 2 Red Diamond

Show
	Rarity = Rare
	Class "Body Armours" "Helmets" "Gloves" "Boots"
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

