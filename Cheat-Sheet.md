# Variables
```
<required> [optional: (default val)]

HexColor: 0xAARRGGBB or 0xRRGGBB
NamedColor: any CSS color name (case-insensitive, no quotes), e.g. black or rebeccapurple; transparent
Integer: integer
Boolean: True/False
String: "string"
EffectColor: Red Green Blue Brown White Yellow Cyan Grey Orange Pink Purple
IconShape: Circle Diamond Hexagon Square Star Triangle Cross Moon Raindrop Kite Pentagon UpsideDownHouse
Operator: = == < > >= <= ! (default always is '=' )
Array: Type[], space delimited, E.G. String[] => "ValueA" "ValueB" "ValueC"
```

# Styles
```
show: <Boolean>

border-color: <color:hexcolor>
border-color: <color:NamedColor>
border-color: <red:int 0-255> <green:int 0-255> <blue:int 0-255> [alpha:int 0-255]
border-color-alpha: <alpha:int 0-255>
border-color-red: <red:int 0-255>
border-color-blue: <blue:int 0-255>
border-color-green: <green:int 0-255>

font-color: <color:hexcolor>
font-color: <color:NamedColor>
font-color: <red:int 0-255> <green:int 0-255> <blue:int 0-255> [alpha:int 0-255]
font-color-alpha: <alpha:int 0-255>
font-color-red: <red:int 0-255>
font-color-blue: <blue:int 0-255>
font-color-green: <green:int 0-255>

font-size: <size:int 1-45>

bg-color: <color:hexcolor>
bg-color: <color:NamedColor>
bg-color: <red:int 0-255> <green:int 0-255> <blue:int 0-255> [alpha:int 0-255]
bg-color-alpha: <alpha:int 0-255>
bg-color-red: <red:int 0-255>
bg-color-blue: <blue:int 0-255>
bg-color-green: <green:int 0-255>

alert: <"enabled"|"disabled">
alert: <id:int 1-16> [volume:int 0-300] [style:"global"|"positional"]
alert-id: <id:int 1-16>
alert-volume: <volume:int 0-300>
alert-style: <"global"|"positional">

alert-path: <path:string>
alert-path: <"enabled"|"disabled">

drop-sound: <"enabled"|"disabled">

icon: <"enabled"|"disabled">
icon: <size:int 0-2> [color:EffectColor] [shape:IconShape]
icon-size: <size:int 0-2>
icon-color: <color:EffectColor>
icon-shape: <shape:IconShape>

pillar: <"enabled"|"disabled">
pillar: <color:EffectColor> [duration:"Permanent"|"Temporary"]
pillar-color: <color:EffectColor>
pillar-duration: <duration:"Permanent"|"Temporary">
```

Named colors use alpha 255; `transparent` is `0 0 0 0`. Use `font-color-alpha`, `border-color-alpha`, or `bg-color-alpha` to override alpha. See [[Styles#namedcolor]] for details.

# Filter Conditions

See: https://www.pathofexile.com/item-filter/about

Note: 
* The `Prophecy` and `ArchnemesisModifier` conditions are currently not supported.
* The Continue command is currently not supported (planned to be remedied shortly)

# Advanced Filter Commands

```
Style [stylename string[]...];
HasValue [value string[]...];
IsTrue [value:Boolean];
```