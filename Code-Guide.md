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

## Commands

So what's a command? Well, pretty much everything is. Each line of code declares a command, most of which should be familiar to anyone who's worked with `.filter` files, with the addition of the new (and very important! `Style` command, which we will get to later.

It's important to note that everything declared in a Parent will either Inherit, Be Overridden by, Appended by, or Extended by the Child.

Which happens depends entirely on the type of command. For now I won't list off any commands except the custom `Style`(which is coming down below, trust me we will get to it!) because the [[official web page|https://www.pathofexile.com/item-filter/about]] covers them quite nicely.

**Note: a `.filterx` file does NOT support any of the `Actions`, only `Conditions` are supported**
This means your `.filterx` cannot have any of:

* SetBorderColor 
* SetTextColor
* SetBackgroundColor
* SetFontSize 
* PlayAlertSound 
* PlayAlertSoundPositional
* DisableDropSound
* EnableDropSound
* CustomAlertSound 
* MinimapIcon 
* PlayEffect 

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

List conditions such as `Class` and `BaseType` combine their values when they use the same operator. Leaving out the operator means `=`, so a child's `Class` list is appended to its parent's `Class` list in the example below.

Different operators remain separate conditions. For example, `BaseType "Ring";` and `BaseType ! "Iron";` keep both comparisons.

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
HasInfluence "Shaper" "Elder" "Crusader" "Hunter" "Redeemer" "Warlord" "None";
```
Works *exactly* the same as this command:
```
HasInfluence 
    "Shaper" "Elder" "Crusader" "Hunter" 
    "Redeemer" "Warlord" "None";
```

## Abstract Blocks

Abstract blocks provide conditions and styles for their children. Only their ordinary child blocks appear in the resulting `.filter` file.

You define an abstract block the same way as a normal one, however you use the `[` / `]` brackets, instead of the usual `{` / `}` braces.

This is intentional in design, the point being that you may want to define a form of parent block that many child blocks can inherit from, *without* the parent block also producing its own lone output.

For example consider this normal case:

```
{
    Identified True;
    {
        Rarity Normal;
    }
    {
        Rarity Magic;
    }
}
```
This would produce an output along the lines of:
```
Show
    Identified True
    Rarity Magic
Show
    Identified True
    Rarity Normal
Show
    Identified True
```
Note the presence of that third block that was produced, which is the parent encapsulating block producing output:
```
{
    Identified True;
    ...
}
```
You may, in some cases, not want this "incomplete" parent block to actually produce output, and instead be ignored. Doing so simply requires the use of the `[` / `]` square brackets instead, like so:

```
[
    Identified True;
    {
        Rarity Normal;
    }
    {
        Rarity Magic;
    }
]
```
Which will produce:
```
Show
    Identified True
    Rarity Magic
Show
    Identified True
    Rarity Normal
```

Now that trailing encapsulating parent block doesn't produce output, *but* the children blocks do **while still inheriting the filter commands and styles of the parent**

## Using statements

You can split your filter across files with `using` statements. Paths are relative to the file containing the statement, and paths with spaces can be quoted.

Place `using` statements at the file root. Imported filters inherit the importing file's root conditions and styles, while keeping a root block of their own.

Commands at an imported file's root apply to that file and its children. Other blocks in the importing file keep their own conditions and styles.

Importing the same file again repeats its contribution.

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

## Comments

In `.filterx` files, comments begin with `#` and continue to the end of the line.

In `.fss` files, put comments between `/*` and `*/`, for example `/* Styles for currency */`.

```
# You can comment your code like this!
Style hidden; # inline comments are supported too!
```

# Styles

Now we move on to the second half of PoeFilterX architecture, the `.fss` files which stand for "Filter Style Sheet". Those familiar with CSS likely already have recognized the syntax, but lets dig in shall we?

To begin with a Style Sheet declares itself like so
```
class-name {
   style-command: value;
   ...
}
```

`class-name` declares the **Style Class**. This guide uses names like `high-value` and `gear`. Style names are case sensitive.

Everything inside the braces `{ ... }` is a **Style Command** belonging to that class.

## The Style Command

And now we get to the Style Command, hurrah!

The Style Command is a non-operator list command (which means children blocks **append** to the list of their parents) in which you declare case sensitive **Style Classes**

All of the **Style Commands** those classes declared in their blocks will be invoked against the matching filter **in order of Rank**

## Style Rank

Styles apply in declaration order. Imported stylesheets contribute their declarations where their `using` statement appears.

You can declare the same class name again to add or override properties later. All matching declarations apply in order.

The order of names in `Style class-a class-b;` leaves that declaration order intact. Repeating a name in the `Style` command applies the same class once.

For example given the following Style Classes:

```
class-a {
    ...
}
class-b {
    ...
}
```

`class-a` would have a Rank of 1, and `class-b` would have a Rank of 2.

This means if a Filter Block has its `Style` command use both classes like so:

```
{
   Style class-a class-b;
}
```
It would be the same as if it also declared:
```
{
   Style class-b class-a;
}
```

`class-a` will apply its styles first, *then* `class-b` will apply its respective changes.

## Which Blocks Produce Output?

Apply a style with `Style` to include a block in your filter. Children inherit their parent's styles, so you can set a default at the file root.

Ordinary `{ ... }` blocks also need at least one condition, either declared directly or inherited.

A file's root block can provide a fallback rule with no conditions when its styles produce an action, such as a background color.

Abstract `[ ... ]` blocks provide inherited conditions and styles for their children. A failed `HasValue` or `IsTrue` guard skips the guarded block and its children.

## Style List

[[You can see the complete documentation of every style here|Styles]]

## Overriding by Rank

You will notice in the list that for most given styles there are both commands for the Style as a whole, and then more precise commands to modify one specific part of the command, for example the command `icon` can take up to three arguments, `Size`, `Color`, and `Shape` in that order. But there are *also* the commands `icon-size`, `icon-color`, and `icon-shape` which let you modify one of those values directly.

This is a powerful utility as it allows you to manipulate your styles in a multi-vector approach. Consider the following code:

```
high-value{
   icon-size: 0;
   icon-color: Red;
}
med-value {
   icon-size: 1;
   icon-color: Yellow;
}
low-value {
   icon-size: 2;
   icon-color: Blue;
}
gem {
  icon-shape: Triangle;
}
armour {
  icon-shape: Diamond;
}
currency {
  icon-shape: Circle;
}
```

With this paradigm you can do things like:
```
Style low-value currency;
```
and
```
Style high-value gem;
```

Allowing you declare a "matrix" of minimap icons. This applies the same to every other part of styles. You can declare `pillar-color` separate from `pillar-duration`

## Usings

Just like `.filterx` files you can also inherit `.fss` files the same way. If you could achieve the same as above but break it up over multiple files like so:

`MyFilterName.filterx` : 
```
using MyFilterName.fss;
{
   .....
}
```

`MyFilterName.fss` : 
```
using Values.fss;
using Types.fss;
```

`Values.fss` : 
```
high-value{
   icon-size: 0;
   icon-color: Red;
}
med-value {
   icon-size: 1;
   icon-color: Yellow;
}
low-value {
   icon-size: 2;
   icon-color: Blue;
}
```
Types.fss : 
```
gem {
  icon-shape: Triangle;
}
armour {
  icon-shape: Diamond;
}
currency {
  icon-shape: Circle;
}
```

The above files would have a dependency tree of:
```
 MyFilterName.filterx
           V
    MyFilterName.fss
     /           \
Values.fss    Types.fss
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

You may also (and this is the recommended way) inject variables via .json files, for example the following .json file would also work:

```
{
    "YourVariableNameHere": ["Gloves"]
}
```

Each variable in a JSON file must be an array of strings, as shown above.

Place the `using` statement before commands that consume its variables. When imported JSON files supply the same key, their arrays are combined and duplicate values are removed.

Environment variables override imported JSON values. Command line variables override environment variables.

A missing variable expands to an empty value. Use `HasValue` to guard rules that depend on it.

## Usings

.json files are injected via using statements as well, from .filterx files. IE:

```
using MyVariables.json;
```

A `.filterx` file can use `.filterx`, `.fss`, and `.json` files. A `.fss` file can use other `.fss` files.

Circular imports produce a build error identifying the import.

## HasValue Command

An extra command, `HasValue` is added to assist with variable injection as a mechanism by which to enable/disable blocks based on if a variable is supplied vs not.

The usage is

`HasValue %VariableName%;`

HasValue when present in a block will enable/disable the rendering of that block (and all children) based on whether *any* characters/text is present inside of `VariableName` (or any other Variable Name you provide)

This can be handy as you may frequently find yourself loading up variables as "arrays" of data (often lists of base types), but sometimes you can end up with empty arrays which would produce a filter like:

```
BaseType  ;
```

Which will cause all sorts of problems. Adding in the `HasValue` check will let you completely drop entire blocks that depend upon an injected variable that *might* be empty.

A good example of this would be if you use variables to load price data from poe.ninja and then organize it into "tiers" of value. It's quite possible one of your tiers though ends up empty, and you'd want to disable the associated rules for that tier at compile time!
# Packages

You can use filters, stylesheets, and variable files from Git repositories.

First declare a package at the top level of your entrypoint:

`import freddy from "https://github.com/Freddy/freddies-fancy-filter-pack.git";`

Then choose the file you want to use:

`using @freddy/main.filterx;`

`freddy` is the alias you chose in the `import` statement. Paths beginning with `@freddy/` refer to files inside that package.

See [[Packages]] for restoring packages, updating them, and pinning a version.
