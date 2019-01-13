The file, raub_render.lua, adds some new, useful functions to the render module.

***

# render.DrawStencilTestColors
CLIENT render.DrawStencilTestColors( context_3d, layers, opacity=64 )
## Description
This function draws a different color for each stencil value from 0 through the value of layers. This is very useful for debugging stencil stuff.

The opacity is a value from 0 through 255, and defaults to 64.
## Arguments
* context_3d : Boolean
* layers : Number
* opacity : Number