**The ATH Lua API** _(THIS DOC IS VERY INCOMPLETE)_
-------------------------------
In this document all functions will be listed and explained if necessary.
Note that this is a documentations, not a tutorial! To learn Lua, concern the LuaManual.pdf or Google.

-------------------------------
Custom Types
-------------------------------
_types implemented by the ATH API specification_

- `vec2` 
    - `x`, `y`
- `vec3` 
    - `x`, `y`, `z`
- `vec4` 
    - `r`, `g`, `b`, `a`

All vec types are also available with an appended 'f' (e.g. vec3f) to make them contain floating point values instead of integers)


- `UIRect` : `UIRect(<float>all)`, `UIRect<float>(x, y, w, h)`
    - `x`, `y`, `w`, `h`
    - `<UIRect>Rect:HSplitMid(<UIRect>Top, <UIRect>Bottom)`
        - split 'Rect' horizontally in the middle and store the parts in 'Top' and 'Bottom'
    - `<UIRect>Rect:HSplitTop(<float>Cut, <UIRect>Top, <UIRect>Bottom)`
        - cuts 'Cut' units of 'Rect' from top, stores it in 'Top' and the rest in 'Bottom'
    - `<UIRect>Rect:HSplitBottom(<float>Cut, <UIRect>Top, <UIRect>Bottom)`
        - cuts 'Cut' units of 'Rect' from bottom, stores it in 'Bottom' and the rest in 'Top'
    - `<UIRect>Rect:VSplitMid(<UIRect>Left, <UIRect>Right)`
        - split 'Rect' vertically in the middle and store the parts in 'Left' and 'Right'
    - `<UIRect>Rect:VSplitLeft(<float>Cut, <UIRect>Left, <UIRect>Right)`
        - cuts 'Cut' units of 'Rect' from left, stores it in 'Left' and the rest in 'Right'
    - `<UIRect>Rect:VSplitRight(<float>Cut, <UIRect>Top, <UIRect>Bottom)`
        - cuts 'Cut' units of 'Rect' from right, stores it in 'Right' and the rest in 'Left'
    - `<UIRect>Rect:Margin(<float>Cut, <UIRect>New)`
        - margins 'Rect' by 'Cut' units and stores it in 'New'
    - `<UIRect>Rect:HMargin(<float>Cut, <UIRect>New)`
        - margins 'Rect' horizontally by 'Cut' units and stores it in 'New'
    - `<UIRect>Rect:VMargin(<float>Cut, <UIRect>New)`
        - margins 'Rect' vertically by 'Cut' units and stores it in 'New'


- `QuadItem` : `QuadItem()`, `QuadItem<float>(x, y, w, h)`

- `LineItem` : `LineItem()`, `LineItem<float>(x, y, w, h)`

- `ButtonContainer` : `ButtonContainer()`


-------------------------------
API LAYOUT
-------------------------------
 - `Game`
    - `.Client`
        - `.Tick`
        - `.IntraGameTick`
        - `.PredIntraGameTick`
        - `.PredGameTick`
        - `.LocalTime`
        - `.ConnTime`
        - `:Connect(<string>Address)`
        - `:Disconnect()`
        - `:DummyConnect()`
        - `:DummyDisconnect()`
        - `:DummyConnected()`
        - `:DummyConnecting()`
        - `:SendInfo(<bool>IsFirstInfo)`
        - `:RconAuth(<string>Name, <string>Password`)
        - `:RconAuthed()`
        - `:RconSend(<string> Command)`
        - `.FPS`
        - `.State`
        - `:DemoStart(string>Filename, <bool>WithTimestamp, <int>RecorderID)`
        - `:DemoStop(<int>RecorderID)`
        - `:Quit()`

    - `.Chat`
    - `.Console`
    - `.ServerInfo`
    - `.Emote`
    - `.HUD`
    - `.Menus`
    - `.Voting`
    - `.SpecInfo`
    - `.Input`
    - `.Collision`
    - `.Ui`
    - `.RenderTools`
    - `.LocalTee`
    - `.LocalCID`
    - `.Players(<int>ClientID)`
    - `.Tuning()`
    - `.CharSnap(<int>ClientID)`

- `Engine`
    - `.Graphics`
    - `.TextRender`
    - `.Input`
    - `.Curl`

-------------------------------
Libraries
-------------------------------
_some stuff that we provide to help you_

To use a library in your script, you must do `Import<libname>`. Following, all libraries are listed by their names.

- general
    - `<string>_CWD` - The path of the current script (relative)
    - `<string>_ScriptFileName` - The name of the currrent script, including the extension (".lua" or ".clc")
- stringutils
    - `<bool> _StringStartsWith(<string>Str, <string>Find)` - returns true of the given 'Str' starts with 'Find' (case-sensitive; exact matches only)
    - `<string, string> _StringSplit(<string>Str, <string>Delim)` - searches for the first occurrence of 'Delim' , splits the string into two halves and returns both of them. If 'Delim' cannot be found, it returns 2 empty strings ("")
    - `<table> _StringUnpackArgs(<string>Str, [<string>Delim=" "])` - splits 'Str' at every 'Delim' and puts the parts into a table that is then being returned. The table is 1-based.
    - `<string> _StringRTrim(<string>Str)` - strips all trailing whitespaces from 'Str' and returns the result.
- algorihm
- twutils
- logger
- config