# Syntax notes:

`<required argument:type restrictions>`

`[optional argument:type restrictions]`

For example:

`<level:int 0-100>`

Would imply a required argument that is an integer of the values 0 to 100 (inclusive)

# Argument Types:

## HexColor

A hexicode (0-F) value in the form of either:

* `0xAARRGGBB`
* `0xRRGGBB`

Mapping to the Alpha/Red/Green/Blue fields of a color. The latter assumes an Alpha value of `0xFF`

For example: `0xFFFFFFFF` would be White.

## Integer

Value of 0 or more.

## Boolean

`True` or `False`, non case sensitive.

## String
Some words. Encapsulating with quotes `"..."` will let you include spaces in the string.

`This and That` will provide three arguments, without spaces.

`"This and That"` will provide a single argument, with spaces.

# show

### Usage
`show: <boolean>`

### .filter mapping

`Show` vs `Hide` commands

# border-color

### Usage
`border-color: <color:hexcolor>`

`border-color: <red:int 0-255> <blue:int 0-255> <green:int 0-255> [alpha:int 0-255]`

### .filter mapping

`SetBorderColor`

# border-color-alpha

### Usage
`border-color-alpha: <alpha:int 0-255>`

### Remarks

Writes the Alpha field of `SetBorderColor` **without** modifying the other fields.

# border-color-red

### Usage
`border-color-red: <red:int 0-255>`

### Remarks

Writes the Red field of `SetBorderColor` **without** modifying the other fields.

# border-color-blue

### Usage
`border-color-blue: <blue:int 0-255>`

### Remarks

Writes the Blue field of `SetBorderColor` **without** modifying the other fields.

# border-color-green

### Usage
`border-color-green: <green:int 0-255>`

### Remarks

Writes the Green field of `SetBorderColor` **without** modifying the other fields.

# font-color

### Usage
`font-color: <color:hexcolor>`

`font-color: <red:int 0-255> <blue:int 0-255> <green:int 0-255> [alpha:int 0-255]`

### .filter mapping

`SetTextColor`

# font-color-alpha

### Usage
`font-color-alpha: <alpha:int 0-255>`

### Remarks

Writes the Alpha field of `SetTextColor` **without** modifying the other fields.

# font-color-red

### Usage
`font-color-red: <red:int 0-255>`

### Remarks

Writes the Red field of `SetTextColor` **without** modifying the other fields.

# font-color-blue

### Usage
`font-color-blue: <blue:int 0-255>`

### Remarks

Writes the Blue field of `SetTextColor` **without** modifying the other fields.

# font-color-green

### Usage
`font-color-green: <green:int 0-255>`

### Remarks

Writes the Green field of `SetTextColor` **without** modifying the other fields.

# bg-color

### Usage
`bg-color: <color:hexcolor>`

`bg-color: <red:int 0-255> <blue:int 0-255> <green:int 0-255> [alpha:int 0-255]`

### .filter mapping

`SetBackgroundColor`

# bg-color-alpha

### Usage
`bg-color-alpha: <alpha:int 0-255>`

### Remarks

Writes the Alpha field of `SetBackgroundColor` **without** modifying the other fields.

# bg-color-red

### Usage
`bg-color-red: <red:int 0-255>`

### Remarks

Writes the Red field of `SetBackgroundColor` **without** modifying the other fields.

# bg-color-blue

### Usage
`bg-color-blue: <blue:int 0-255>`

### Remarks

Writes the Blue field of `SetBackgroundColor` **without** modifying the other fields.

# bg-color-green

### Usage
`bg-color-green: <green:int 0-255>`

### Remarks

Writes the Green field of `SetBackgroundColor` **without** modifying the other fields.

# font-size

### Usage
`font-size: <size:int 0-255>

### .filter mapping

`SetFontSize`

# alert

### Usage
`alert: <id:int 1-16> [volume: int 0-300] ["global"(default)|"positional"]`

### .filter mapping
`global` arg will map to `PlayAlertSound` vs `positional` arg will map to `PlayAlertSoundPositional`

### Examples
`alert: 10 150 positional`

`alert: 15 100 global`

# alert-id

### Usage
`alert-id <id:int 1-16>`

### .filter mapping
Maps to the `Id` field of `PlayAlertSound` / `PlayAlertSoundPositional` without modifying other fields.




### .filter mapping

`SetFontSize`