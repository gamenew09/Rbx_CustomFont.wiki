## Creating a sprite text object

Calling this module will return a table that contains four functions:
- Label - *Used for creating a sprite text label.*
- Button - *Used for creating a sprite text button.*
- Box - *Used for creating a sprite text box.*
- Replace - *Used to replace a normal text object with a sprite text object.*

Label, Button and Box all require the same parameter, the font name you plan on using:

```Lua
local fonts = require(some_location.rbx_CustomFont);

local sprite_label = fonts.Label("Roboto");
local sprite_box = fonts.Box("Roboto");
local sprite_button = fonts.Button("Roboto");
```

Replace on the other hand requires two parameters, the font name and the object you're replacing:

```Lua
local label = Instance.new("TextLabel");
local fonts = require(some_location.rbx_CustomFont);

label = fonts.Replace("Roboto", label);
```

## Integration

Sprite text objects when used and called in scripts aren't actually text objects. In reality they're userdata pretending to be text objects. This is a good thing though! With userdata metamethods can be invoked and the module can make your experience almost seamless when working with sprite objects. That means you can interact with a sprite text object like you would with any other text object.

```Lua
local fonts = require(some_location.rbx_CustomFont);

local label = fonts.Label("Roboto");
label.Text = "Hello world!";
label.Size = UDim2.new();
label.Position = UDim2.new(0.5, 0, 0.5, 0);
```

However, it's important to remember that in the above case "label" is in fact just userdata and not actually a physical object. Which means we can't treat it as such...

```Lua
local fonts = require(some_location.rbx_CustomFont);

local label = fonts.Label("Roboto");
Instance.new("Part", label); -- Error!
```

this may leave you wondering, "Ego, sometimes I need to access the actual object!". Don't worry I thought of that. In order to call the actual physical object we simply call the sprite text object like a function

```Lua
local fonts = require(some_location.rbx_CustomFont);

local label = fonts.Label("Roboto");
Instance.new("Part", label()); -- Success!
```

This also affects methods but more on that below.

**A note on sizes:**

If the font you're using doesn't have the exact same font sizes available as the Enums offered [here](http://wiki.roblox.com/index.php?title=API:Enum/FontSize). You will have to use the FontPx property. If you do have those exact font sizes then you will be able to use the FontSize property otherwise is will be unresponsive.

## Methods

As I just mentioned above sprite text objects are custom userdata. That means that if we want to call methods that are attached to their "real object" (meaning their physcial representaion) we have to normally call the sprite text object with brackets. However, there are a few methods I've written that can be used directly on the sprite text object as they're better suited to the uniqueness of the object.

- :Destroy()
  - Simply put the only difference is that this will remove both the object and the wrapped data.
- :CharData(index)
  - Gets Character data for index, so you can set color and other properties separately from the `TextColor3` property.
- :ClearAllChildren()
  - Since the lettering in the text is made up of multiple sprites and the custom properties are children of the text object, using the normal method would clear the text as well. This removes all children unrelated to the custom object.
- :GetChildren()
  - Similar to above this gathers all children unrelated to the custom object.
- :TextFits()
  - Returns a true of false value based on whether the text fits on the text object or not.
- :Revert()
  - Makes the object normal text again. 
  - Also returns the unwrapped object. Make sure to set this to the variable you're using.

Remember you can still use any of the default methods as long as you call them on the "real object".

## Properties

The sprite text object has a few custom properties attached to it. These can be accessed either as a physical value object that's a direct child of the real object or, as a key index in the sprite text object table.

- Scale
  - Stretches text and shrinks the text. Don't use if you want highquality text.
- FontPx
  - This property is a bit special. It controls the font size used. It's always available in table form but it will not be created as a physical value object if the font in question has all the sizes in the current FontSize enum list. In that case it will use the FontSize property of the real object.
- FontName
  - Changes the font being used by that sprite text object.