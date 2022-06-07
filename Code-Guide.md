# FilterX Code Info

Let's start by looking at some example `.filterx` code to familiarize ourselves with how the structure works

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
Well, there's certainly some differences there. Let's start by first addressing the concept of **Nested Blocks**. 

## Nested Blocks

In PoeFilterX you can nest a block inside of another block. A file in of itself also exists as one single large block (call the Root block) that all blocks within are declared as a child of. You can see that the very first command:

`Style hidden;`

Is declared outside the scope of a block, which means it's simply existing in the "root" block. You declare a block of code using the `{ ... }` curly braces, and can nest them effectively infinitely.

Whats important is that Nested Blocks inherit all the **Commands** of their parent block as if those same commands had been declared at the top of their block.

So this parent+child block combo:
```
{
    Rarity Rare;
    Style gear high-value;
    {
        ItemLevel < 60;
        Style gear med-value;
    }
}
```
Works the same as if you had declared them non-nested like:
```
{
    Rarity Rare;
    Style gear high-value;
}
{
    Rarity Rare;
    ItemLevel < 60;
    Style gear high-value med-value;
}
```

But you may notice right away if you did such a thing, that would certainly produce a *lot* of duplicate lines of code.

## "Reversed" Block Order

GGG made the decision to have blocks prioritize "top down", such that the "first to match" was the block that is used.

I have never liked this, in most programming languages precedence is that the last declared block "overrides" earlier, such that each block you declare can potentially "overwrite" prior blocks if they intersect. Children blocks come "after" parent blocks, furthermore.

In other words, if you're `.filterx` file declares blocks as:

```
# The Root Block
{
   # Block A
}
{
   # Block B
   {
      # Block C
   }
}
```

This will produce a filter file that would declare blocks in order of C -> B -> A -> Root.

**I currently am planning however to add an option flag you can declare at the start of the file to set the order blocks are parsed out in, for those that want it in reverse order still**

## Commands

So what's a command? Well, pretty much everything is. Each line of code declares a command, most of which should be familiar to anyone who's worked with `.filter` files, with the addition of the new (and very important! `Style` command, which we will get to later.

It's important to note that everything declared in a Parent will either Inherit, Be Overridden by, Appended by, or Extended by the Child.

Which happens depends entirely on the type of command. For now I won't list off any commands except the custom `Style`(which is coming down below, trust me we will get to it!) because thats [[poewiki link|https://www.poewiki.net/wiki/Guide:Item_filter_guide#Conditions]] covers them quite nicely.

Let's break down each case:

### Inherit

This is the easiest one, if you don't declare the same command at all in the child block, the parent's block will take precedence as the default.

In the example above you can see how the parent block declared:
```
Rarity Rare;
```
And since the child block didn't have any `Rarity` command at all, it merely directly inherited the Parent's command 1:1

### Override

Some commands are simple. At this time exclusively speaking, all of the `Boolean` commands (the ones that can only be True or False) will override if you declare them in the child block.

For example:
```
{
    Rarity Rare;
    Identified False;
    Style identified;
    {
        Identified True;
        Style hidden;
    }
}
```
Would be the same as if you declared:
```
{
    Rarity Rare;
    Identified False;
    Style identified;
}
{
    Rarity Rare;
    Identified True;
    Style identified hidden;
}
```

You'll notice that the `Identified` child field overrode the Parent's, from False to True.

### Extend

The second type of command are the "Operator" commands. These one's have the optional "Operator" you can apply to them (defaults to `=` if not specified)

These will look like:

```
CommandName Operator Item1 Item2 Item3
```

Some examples include `EnchantmentPassiveNum`, `SocketGroup`, `Quality`, etc etc. When you declare the same Command type in both Parent and Child, the two will be declared together in the resulting block.

So for example:
```
{
    Quality < 19;
    {
        Quality > 10;
    }
}
```
Would be the same as:
```
{
    Quality < 19;
}
{
    Quality < 19;
    Quality > 10;
}
```

Which means the Child/Second block will only match items with a quality greater than 10 **and** less than 19.

### Append

The final possibility is for **Non Operator** list based Commands. When you declare a child's command of the same type as the parents, the Child's list effectively is appended to the Parents.

So for example:
```
{
    Class "Body Armours" "Helmets";
    {
        Class "Gloves" "Boots";
    }
}
```
Is the same as:
```
{
    Class "Body Armours" "Helmets";
}
{
    Class "Body Armours" "Helmets" "Gloves" "Boots";
}
```

## Semicolons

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

## Variable Injection

The final supported advanced functionality is the ability to inject in Environment and Command Line Argument variables in your `.filterx` file.

To declare a variable replacement you simply just encapsulate it with the % symbol, for example:

```
{
   Class %YourVariableNameHere%;
}
```

Any Environment variables prefixed with `POEFILTERX_` will automatically be loaded in and can be accessed (sans the prefix), so for the above example the environment variable with the key `POEFILTERX_YourVariableNameHere` would be a match.

You can also pass in variables to the build command using the `--` prefix, for example:

`poefilterx build --YourVariableNameHere "Gloves"`

Would produce the following block:

```
{
   Class "Gloves";
}
```

## Using statements

Finally, and one of the more powerful features of PoeFilterX, is the ability to reference other separate `.filterx` files. When you do this it effectively injects that entire file's blocks in the spot you called the `using` statement.

For example if you had these two files:

`FilterBase.filterx` :
```
using MyFirstFilter.fss;
Style hidden;
{
    Rarity Rare;
    Identified True;
    Style gear high-value;
    {
        ItemLevel < 60;
        Style gear med-value;
    }
}
```

`FilterExtender.filterx` : 
```
using FilterBase.filterx;
{
    Rarity Magic;
    Identified True;
    Style gear med-value;
    {
        ItemLevel < 60;
        Style gear low-value;
    }
}
```

This would effectively work as if you had declared:

```
Style hidden;
{
    Rarity Rare;
    Identified True;
    Style gear high-value;
    {
        ItemLevel < 60;
        Style gear med-value;
    }
}
{
    Rarity Magic;
    Identified True;
    Style gear med-value;
    {
        ItemLevel < 60;
        Style gear low-value;
    }
}
```

In one single file. **This allows you to create one filter that "inherits" or "extends" another existing filter**

An example use case would be if you wanted a "base" filter file for all your "applies to everything" cases, and then extension filters for various use cases. You may want to, perhaps, have a specific filter for your SSF Necromancer witch that highlights ideal rare bases for the build to use for crafting, then another specific filter for your Trade League Assassin build.

You could utilize `using` statements such that your "core" library of highlighting is all declared in the "base" .filterx file, and then smaller files for each use case each inherit from it and add additional rules.

Furthermore you can organize your filters much more. You may want to have all your filtering for Currencies in one file, crafting recipe bases in another, etc etc, and finally a "root" filter which has `using` statements for each of them.

Which is substantially easier to manage than one giant monolithic `.filter` file, wouldn't you say?

# 

