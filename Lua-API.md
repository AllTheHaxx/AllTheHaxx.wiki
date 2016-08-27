The ATH Lua API
-------------------------------
In this document all functions will be listed and explained if necessary.
Note that this is a documentations, not a tutorial! To learn Lua, concern the LuaManual.pdf or Google.

-------------------------------

### Custom Types
_types implemented by the ATH API specification_

- `vec2` 
    - `x`, `y`
- `vec3` 
    - `x`, `y`, `z`
- `vec4` 
    - `r`, `g`, `b`, `a`

All vec types are also available with an appended 'f' (e.g. vec3f) to make them contain floating point values)


- UIRect
    - `x`, `y`, `w`, `h`
    - `<UIRect>Rect:HSplitMid(<UIRect>Left, <UIRect>Right)` - split 'Rect' in the middle and store the parts in 'Left' and 'Right'
    - `<UIRect>Rect:HSplitMid(<UIRect>Left, <UIRect>Right)` - split 'Rect' 
    - `<UIRect>Rect:HSplitMid(<UIRect>Left, <UIRect>Right)` - split 'Rect' 
    - `<UIRect>Rect:HSplitMid(<UIRect>Left, <UIRect>Right)` - split 'Rect' 