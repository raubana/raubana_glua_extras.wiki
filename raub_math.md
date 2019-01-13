The file, raub_math.lua, adds some new, useful functions to the math module.

***

# math.invlerp
SHARED math.invlerp( c, a, b )
## Description
This function returns a clamped, decimal value from 0 to 1 inclusive, which depends where C is between A and B. For example, if A is -1, B is 1, and C is 0, math.invlerp will return 0.5.

This function breaks if A is equal to B, or if A, B, or C is not a number.
## Arguments
* c : Number
* a : Number
* b : Number
## Returns
* p : Number