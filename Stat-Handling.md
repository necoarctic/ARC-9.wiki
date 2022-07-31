Each stat is handled more automatically than ever. Each stat has a "Base", such as Speed or ReloadTime or Sway. To create a new modifier to it, we add "Mult", e.g. SpeedMult. To make it conditional, we can then add a condition onto it, e.g. SpeedMultSights. This will make adding new conditions easier than ever, as it only needs to be modified in one place - the condition handler.

**To be absolutely clear, this means you can make a nearly unlimited number of stat modifiers.**

Each condition is handled individually according to the specific condition. For instance, the MidAir condition is binary - so modifiers with this condition are applied only if the player is in mind-air. However, the Sighted condition will interpolate between 0 and 1 multiplied by the total multiplier. So if the player is 50% aimed down their sights, and they have an attachment with SpreadMultSighted of 2, their spread will be multiplied by 1.5x. Mults are multiplied together before this happens - if the player has two attachments, one with SpreadMultSighted of 2 and one with 3, ARC9 will only save "6" and thus if the player is halfway sighted, their spread is multiplied by 3.

Modifier classes are Override, Mult, Add, and Hook, processed in that order, as in ArcCW.

Override and Hook modifiers also support _Priority values being assigned to the same attachment or the base weapon for greater control over the order in which they are run. For instance. SpreadOverrideSighted_Priority = 2 on an attachment will cause that attachment's SpreadOverrideSighted to take precedence over all SpreadOverrideSighted values without a priority set or with priority less than 2. Unset priority counts as 1.

Examples:

SpeedMult
AimDownSightTimeHook
AimDownSightOverrideCrouch

ArcCW: Mult_SpeedMult
ARC9: SpeedMult

ArcCW: Override_Firemodes
ARC9: FiremodesOverride

Hooks make a return outside of stat modifications. Hooks (Like "HookT_MinimapPing") are now separated into different types based on how they accept return data. Hooks that do not have a type ("Hook_Whatever") do not accept any return data and are only present for signalling. Both Hooks and Overrides accept \_Priority, just like in ArcCW. Higher priority will be run with precedence. For instance, Hook_RecoilSeed_Priority = 3 means that attachment's Hook_RecoilSeed will be run before any other hook that belongs to an attachment with Hook_RecoilSeed_Priority = 2.

The base weapon is also considered.

HookT: Table hooks. Return a {table} of values. Every hook's returned values are gathered into one big table for later use. Every returned value is used.
HookA: Accumulator hooks. Return an Angle, Vector, or Number - the resulting value is made up of all of these values added together.
HookP: Pipeline hooks. Accept previously returned data, return new data. Each function modifies the data given. Return nil to make no change. Used for things like animation translate.
HookC: Check hooks. Return false to prevent something from happening.

Hooks run in an order that can be compared as such:
1. If A's \[Hook_*\]_Priority value is higher than B (Unspecified is treated as 1) then run it first.
2. If A belongs to a top level slot with lower value than B, run it first.
3. If A and B belong to the same top level slot, the one with the lowest depth will be run first.
4. If A and B have the same depth, the one that belongs to the lowest level sub-slot will be run first.

This is, essentially, a breadth-first tree unwrap which treats each top level slot as its own tree and processes them in numerical order.

 ## List of Conditions
Use these in attachment stats, e.g. AimDownSightsTimeMultCrouch to multiply ADS time when crouching.

 - **NPC**: Enabled when the owner is an NPC.
 - **True**: Enabled when TrueNames is active.
 - **Silenced**: Enabled when a silencer is installed.
 - **UBGL**: Enabled when an underbarrel weapon is active.
 - **MidAir**: Enabled when in mid-air.
 - **Crouch**: Enabled when crouching.
 - **FirstShot**: Enabled on the first shot.
 - **Empty**: Enabled on the last shot of a magazine.
 - **EvenShot**: Enabled on even shots.
 - **OddShot**: Enabled on odd shots.
 - **EvenReload**: Enabled on even reloads.
 - **OddReload**: Enabled on odd reloads.
 - **BlindFire**: Enabled while blind firing.
 - **Sights**: Enabled when sighted.
 - **HipFire**: Enabled when not sighted.
 - **Shooting**: Enabled when constantly shooting.
 - **Recoil**: Scales with bursts.
 - **Move**: Enabled when moving.