The file, raub_debugoverlay.lua, adds some new, useful functions to the debugoverlay module.

If you don't know what the debugoverlay module is, it's an extremely useful set of tools for debugging that you can only see while the convar "developer" is set to 1. You can learn more about it [here](https://wiki.garrysmod.com/page/Category:debugoverlay).

***

# debugoverlay.ThickLine
SHARED debugoverlay.ThickLine( pos1, pos2, size, lifetime, color )
## Description
This function is similar to [debugoverlay.Line](https://wiki.garrysmod.com/page/debugoverlay/Line), except that it uses a 3D rectangular prism for the line instead of an infinitely thin line (which can be difficult to see). This will ignore the depth buffer and draw over everything.
## Arguments
* pos1 : Vector
* pos2 : Vector
* size : Number
* lifetime : Number
* color : Color

***

# debugoverlay.Node
SHARED debugoverlay.Node( pos, size, lifetime, color )
## Description
This is a convenience function for quickly drawing a cube. This will ignore the depth buffer and draw over everything.
## Arguments
* pos : Vector
* size : Number
* lifetime : Number
* color : Color

***

# debugoverlay.Circle
SHARED debugoverlay.Circle( pos, angle, radius, lifetime, color, ignorez )
## Description
This function draws the outline of a circle.
## Arguments
* pos : Vector
* angle : Angle
* radius: Number
* lifetime : Number
* color : Color
* ignorez : Boolean

***

# debugoverlay.AAWireBox
SHARED debugoverlay.AAWireBox( mins, maxs, lifetime, color, ignorez )
## Description
This function draws a wirebox that is aligned to the axes of the world.
## Arguments
* mins: Vector
* maxs: Vector
* lifetime : Number
* color : Color
* ignorez : Boolean