
# Setting up a simple ui window

1. Add `#include "../TGUI/TGUI_manager.lua"` and `#include "../TGUI/TGUI_ui_library.lua"` as the first and second line
```lua
#include "../TGUI/TGUI_ui_library.lua"
#include "../TGUI/TGUI_manager.lua"
-- Workshop ID coming when TGUI is released to the workshop
```
2. create two functions called `init` and `draw`
```lua
function init() 

end
function draw()

end
```
3. In the `init()` function, create a varuable called `ALL_WINDOWS_OPEN = {}` and add this code the the `init()` function
```lua
function init()
  ALL_WINDOWS_OPEN = {}
  tgui_ui_assets = "PATH/TO/TEXTURES"
  table.insert(ALL_WINDOWS_OPEN, {
    firstFrame = true,
    title = "My Simple Window!",
    pos = {x = 180, y = 200},
    size = {w = 256, h = 128},
    minSize = {w =256, h= 128},
    startMiddle = true,
    clip = false,
    content = function(window, dt_w) 
      UiText("hello TGUI!")
    end
  })
end
``` 
#
4. have `dt`as the first parameter in your draw function, example <br>
```lua
function draw(dt) end
```
5. Add `initDrawTGUI(ALL_WINDOWS_OPEN, dt)` to the bottom of the `draw` function
```lua
function draw(dt) 
  -- Your ui code if you have any
  initDrawTGUI(ALL_WINDOWS_OPEN, dt)
end
```
#
end result should look like this, if you can under stand my documenting skills

```lua
#include "../TGUI/TGUI_ui_library.lua"
#include "../TGUI/TGUI_manager.lua"

function init()
  ALL_WINDOWS_OPEN = {}
  tgui_ui_assets = "PATH/TO/TEXTURES"
  -- Your init code
  table.insert(ALL_WINDOWS_OPEN, {
    firstFrame = true,
    title = "My Simple Window!",
    pos = {x = 180, y = 200},
    size = {w = 256, h = 128},
    minSize = {w =256, h= 128},
    startMiddle = true,
    clip = false,
    content = function(window, dt_w) 
      UiText("hello TGUI!")
    end
  })
end

function draw(dt)
  -- Your ui code
  initDrawTGUI(ALL_WINDOWS_OPEN, dt)
end
``` 
## Setting up context menu and other
1. Go to the bottom of the `draw(dt)` function.
2. add `uic_drawContextMenu()` below the `initDrawTGUI(ALL_WINDOWS_OPEN, dt)`
```lua
function draw(dt) 
  -- Your ui code if you have any
  initDrawTGUI(ALL_WINDOWS_OPEN, dt)
  uic_drawContextMenu()
end
```
