Alright, everything is installed and you have confirmed the command `poefilterx version` outputs something reasonable. Let's make our first filter!

# The Basics

A PoeFilterX project is effectively composed of two types of files. `.filterx` files, which handle the filtering logic nearly the same as GGG's `.filter` file, with a few advanced tweaks that make all the world of a difference.

Start by creating a folder anywhere you wish, this will be your project folder. Let's name it something handy like `/MyFirstFilter`

Next up within that folder we need to create two files, `MyFirstFilter.filterx` and `MyFirstFilter.fss`

Create both of these in the folder, and then open them up with your text editor of choice. I am a big fan of [[Visual Studio Code|https://code.visualstudio.com/]]

Paste the following into the respective files and save them.

`MyFirstFilter.filterx`:
```
using MyFirstFilter.fss;

Style hidden;
{
    Rarity Rare;
    Identified True;
    Class "Body Armours" "Helmets" "Gloves" "Boots";
    Style gear high-value;
    {
        ItemLevel < 60;
        Style gear med-value;
    }
}
```

`MyFirstFilter.fss`:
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

And in the terminal run the command `poefilterx build`, if all goes well it should auto-detect `MyFirstFilter.filterx` and transpile it into `MyFirstFilter.filter` in the same directory.

If you open that file up, you should see the following:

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

Aight, so now that you understand the basics, let's crack into what PoeFilterX brings to the table that really changes the game. Let's take a look at an example `.filterx` block.

```
Style hidden;
{
    Rarity Rare;
    Identified True;
    Class "Body Armours" "Helmets" "Gloves" "Boots";
    Style gear high-value;
    {
        ItemLevel < 60;
        Style gear med-value;
    }
}
```
Well, there's certainly some differences there. Let's start by first addressing the concept of **Nested Blocks**. In PoeFilterX you can nest a block inside of another block. A file in of itself also exists as one single large block (call the Root block) that all blocks within are declared as a child of. You can see that the very first line:

`Style hidden;`

Is declared outside the scope of a block, which means it's simply existing in the "root" block. You declare a block of code using the `{ ... }` curly braces, and can nest them effectively infinitely.

Whats important is that Nested Blocks inherit all the **Commands** of their parent block as if those same commands had been declared at the top of their block.

So what's a command? Well, pretty much everything is. Each line of code declares a command, most of which should be familiar to anyone who's worked with `.filter` files, with the addition of the new (and very important! `Style` command, which we will get to later.

The next difference you might notice is that **.filterx files use semicolon delimitation**, this is mandatory and not implicit (sorry javascript devs!). This however is an important feature as it means, unlike a `.filter` file, **you can declare multiline commands** to help break up longer lines and make them easier to read.

For example this command:
```
HasInfluence "Shaper" "Elder" "Crusader" "Hunter" "Redeemer" "Warlord" "None";`
```
Works *exactly* the same as this command:
```
HasInfluence 
    "Shaper" "Elder" "Crusader" "Hunter" 
    "Redeemer" "Warlord" "None";`
```



