Creating a weapon is simple. A basic template can be found at arc9_base/shared.lua, which contains all the basic stat parameters you can use in a weapon. Simply copy the ones you want to use into your own weapon file, remembering to add SWEP.Base = "arc9_base" to it somewhere as well, and set SWEP.Spawnable = true. Then, you can simply set SWEP.ViewModel to your desired viewmodel.

Due to the TPIK/MirrorVMWM system ARC9 makes use of, **it does not support viewmodels that are not compatible with the Garry's Mod c_hands system.** You should be using this system anyway.

Your weapon will probably not work immediately out of the gate. The reason for this is that all ARC9 weapons require an Animation table to be properly set up. This adds a small amount of extra development effort, but provides a massive amount of versatility for developers to remap animations.

A template Animation table can be found near the bottom of shared.lua, as well as a list of all compatible animations.

At minimum, you must define the following animations:

* fire
* draw
* holster (If your model doesn't have a holster animation, you can use draw with Reverse = true set on the animation entry.)
* reload
* idle
* reload_start (For shotgun reload weapons)
* reload_insert (For shotgun reload weapons)
* reload_finish (For shotgun reload weapons)
* reload_ubgl (For weapons with an integral UBGL)

Here is an example of a SWEP.Animations table:

`

SWEP.Animations = {

    ["fire"] = {
        Source = {"shoot1", "shoot2", "shoot3"},
        -- Source = "mac10_idle",
        Mult = 0.5
    },

    ["fire_iron"] = {
        Source = "idle"
    },

    ["reload"] = {
        Source = "reload1"
    },

    ["draw"] = {
        Source = "draw"
    },

    ["holster"] = {
        Source = "draw",
        Reverse = true
    },

    ["idle"] = {
        Source = "idle"
    }
}

`