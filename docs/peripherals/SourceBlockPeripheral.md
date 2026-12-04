# Source Block

![Image title](../assets/images/peripherals/source_block.png){ align=right width="120" }

The **Source Block** is used to _send_ data to **Create Display Targets**, like the Flap Display, Nixie Tubes, etc.

The peripherals API is identical to a _normal_ [Terminal](https://tweaked.cc/module/term.html), with some feature implementations from the [Window API](https://tweaked.cc/module/window.html). It does not support formatted text, meaing that `setBackgroundColor` and `setTextColor` will be ignored, although they are being provided as well.

## Example

As described above, it acts identical to a terminal:

```lua
local source = peripheral.find("create_source")
local width, height = source.getSize()

source.clear()

source.setCursorPos(width/2 - #("Hello World")/2, height/2)
source.write("Hello World")
```

In addition to that, `getLine` from the window API also can be used:

```lua
-- ...

local printed = source.getLine(height/2)
print(printed)
```

Different to the window API, however, it will only return one line, being the actual text, rather than three lines.

Use `getBlockCount()` when you need to draw content respecting the inter-block pixel gap, such as progress bars:

```lua
local source = peripheral.find("create_source")
local bw, bh = source.getBlockCount()

-- Draw a progress bar across all blocks with native spacing
local filled = 2  -- out of bw total blocks
source.setCursorPos(1, 1)
source.write(string.rep(string.char(167), filled * 4))
source.write(string.rep(string.char(127), (bw - filled) * 4))
```

!!! info
    The update rate for whenever the text is being synced is 1 second. This can, however, be forced to update faster by using an redstone clock on the Display Link.

---

## Metadata

| | |
|-|-|
| Peripheral | v1.2 |
| Attach name | `"create_source"` |
| Attach side | all |

### Events

The RedRouter can send the following event:

| Name | Description | Parameter 1 |
|------|-------------|-------------|
| `"monitor_resize"` | Whenever the display targets size changes. | `string`: **attached_name** |
