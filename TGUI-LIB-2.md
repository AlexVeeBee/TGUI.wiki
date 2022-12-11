# NewTGUIuiLibrary
```lua
function NewTGUIuiLibrary(options: table)
  -> table
```

Creates a new lib
- @field theme string

## Example
```lua
UILIB = NewTGUIuiLibrary({});
```

# Simple Elements

## CreateText
### Complexity 0.1
```lua
(method) TGUI:createText(options: table)
  -> table
```
Creates a text element<br>
@param options table
- @field text string
- @field height integer
- @field fontsize integer

@return — {font=string, size=integer, width=integer, height=integer}

## Example
```lua
UILIB:createText({
    text = "Text",
})
```

## createButton
### Complexity 0.4
(method) TGUI:createButton(options: table)
  -> table
Creates a button element

- @field text string
- @field height integer
- @field width integer
- @field style table styles
- @field color table
```lua 
style = {
    fontPath = "MOD/ui/TGUI_resources/Fonts/TAHOMA.TTF",
    fontSize = 13,
    textcolornormal = {r=c255(255),g=c255(255),b=c255(255),a=1},
    textcolordisabled = {r=c255(255),g=c255(255),b=c255(255),a=1},
}
``` 
- @field func function

@return — {width=integer, height=integer}
## Example
```lua
UILIB:createButton({
  text = "Button",
  func = function()
    DebugPrint("Button pressed")
  end
})
```
