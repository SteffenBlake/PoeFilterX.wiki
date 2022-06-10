# Conditions
Currently all of the following Conditions listed on https://www.pathofexile.com/item-filter/about are supported, **except for the following:**

* Prophecy
* ArchnemesisMod
* Continue (Planned to be added soon)


No Actions are currently supported. Please use Filter Style Sheets and the Style command for this functionality.

# Advanced Commands

## Style
### Usage
`Style [stylename string[]...];`

### Example
`Style my-first-style my-second-style;`

### Remarks

At this time, at compilation time if no style is found to match the `stylename` arguments an error will be logged and all compilation will halt. The `stylename` does *not* currently need to be declared before the Filter Block, you may consume style names that are declared later on in any of your filter files, as long as the style exists by the end of all parsing then it will work.

## HasValue
### Usage
`HasValue [value string[]....]`

### Example
`HasValue %MyInjectedVariable%;`

### Remarks
`HasValue` will parse whether everything that comes after it is, or is not, null/empty/whitespace. Since this is deterministic for normal script args its only purpose is meant for injected variables which are not compile time constants.

If `HasValue` does not pass (the argument(s) are null/empty/whitespace), the **Entire block will be skipped**, that means it will not show up at all in the output filter file.

This is intended to be used in cases where the Injected Variable has the potential to be null/empty, and rather than creating a now invalid block you would prefer the block not be created at all.

Here is an example Filter Block demonstrating this purpose:

```
{
    HasValue %ExaltTier_DivinationCard%;
    BaseType == %ExaltTier_DivinationCard%;
    Style exalt-tier;
}
```

It could potentially occur that the variable `ExaltTier_DivinationCard` is an Empty string, which would produce the following block:
```
{
    HasValue  ;
    BaseType ==  ;
    Style exalt-tier;
}
```
When a String[] command like `BaseType` has no valid arguments, it is skipped. If we for now ignore the functionality of HasValue for the moment, this would effectively result in the following block:

```
{
    Style exalt-tier;
}
```
Which would inherently apply the style to everything since the filtering has now been removed.

However, due to `HasValue`'s behavior, this won't occur. The entire block will be prevented and nothing from it will be written out to the `.filter` file.

## IsTrue
### Usage
`IsTrue [value:Boolean]`

### Example
`IsTrue %MyInjectedBoolean%;`

### Remarks
`IsTrue` will parse the next variable expecting either `True` or `False`. If the value is `False` the entire block, much like `HasValue`, will not be parsed out to the filter file and will be skipped by the transpiler.

The intended use for this command is to provide programmatic capability for one to Enable/Disable entire portions of their code via an injected boolean value.

