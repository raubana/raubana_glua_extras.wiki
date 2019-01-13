The file, raub_smooth_transition.lua, adds a new class called SMOOTH_TRANS for easily managing transition effects. Using these can add an extra layer of polish to an addon or gamemode.

***

# SMOOTH_TRANS:create
CLIENT SMOOTH_TRANS:create( duration )
## Description
This creates a new instance of the SMOOTH_TRANS class.
## Arguments
* duration : Number
## Returns
* smooth_trans : SMOOTH_TRANS

***

# SMOOTH_TRANS:Update
CLIENT SMOOTH_TRANS:Update( [systime] )
## Description
This updates the instance. This must be called before attempting to call GetPercent.
## Arguments
* [systime] : Number

***

# SMOOTH_TRANS:Reset
CLIENT SMOOTH_TRANS:Reset()
## Description
This moves the instance directly to a stable state, which depends on the direction the instance is set to move.

***

# SMOOTH_TRANS:GetPercent
CLIENT SMOOTH_TRANS:GetPercent()
## Description
This returns the percentage of this transition instance, which is from 0 to 1. The instance will move this value depending on its duration and direction.
## Returns
* p : Number

***

# SMOOTH_TRANS:GetRemainingDuration
CLIENT SMOOTH_TRANS:GetRemainingDuration()
## Description
This returns the number of seconds until the instance will reach a stable state. This will be 0 if its already in a stable state.
## Returns
* t_dif : Number

***

# SMOOTH_TRANS:SetDirection
CLIENT SMOOTH_TRANS:SetDirection( direction )
## Description
This changes the direction of the transition; true is forward, false is backwards.
The instance will retain its transition position after this function is called.
## Arguments
* direction : Boolean

***

# SMOOTH_TRANS:SetDuration
CLIENT SMOOTH_TRANS:SetDuration( duration )
## Description
This changes the duration of the transition.

The instance will NOT retain its transition position after this function is called (This is a feature that has yet to be implemented).
## Arguments
* duration : Number