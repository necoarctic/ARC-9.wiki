ARC9 has a custom localization system mostly inherited from ArcCW. Its main benefit compared to GMod's localization library is being able to localize phrases serverside, hotloading changes, as well as string-to-phrase translation.

## Creating a localization file
All localization files should exist in `lua/arc9/common/localization/[name]_[lang].lua`, where `[name]` is a string name for your addon and `[lang]` is the language name (see https://wiki.facepunch.com/gmod/Addon_Localization for a list of valid languages).

The first line should define a global table L. This table will contain all phrases for this localization file. You may fill this table with string keys and string values (in specific cases, non-string values are accepted).

Example:

```lua
L = {}

L["autostat.damagemax"] = "Close Range Damage"
L["arc9_myatt.printname"] = "Cool Attachment"
```

Since this is a Lua file, you may run arbitrary code within the file, although the L global table must be defined and populated.

**As convention, please keep all localization file names and key names lowercase.**

## Localizing Attachments
To translate attachment name and description fields, use the attachment shortname followed by the field name, e.g. `arc9_acog.printname`.
If your addon uses TrueNames, you may also append `.true` to have a seperate localization for truenames, e.g. `arc9_acog.description.true`

The following fields are currently supported for attachments:
- PrintName
- CompactName
- Description

You may also add custom Pros and Cons. To do so, add the localization phrase in `ATT.Pros` or `ATT.Cons`, and localize it accordingly. The phrase names are completely arbitrary, but we recommend following the convention of `[shortname].[pro/con].[number]` if it is specific to the attachment.

Example:

```lua
-- In arc9_my_acog.lua
ATT.PrintName = "My ACOG"
ATT.Description = "This is so cool!"
ATT.Pros = {
  "arc9_my_acog.pro.1",
  "arc9_my_acog.pro.2",
}
ATT.Cons = {"arc9_my_acog.con.1"}

-- In the localization file
L = {}
L["arc9_my_acog.printname"] = "Mein ACOG"
L["arc9_my_acog.description"] = "Das ist so cool!"

L["arc9_my_acog.pro.1"] = "+100% Epicness"
L["arc9_my_acog.pro.2"] = "+200% Awesomeness"
L["arc9_my_acog.con.1"] = "No random critical hits"
```

## Localizing Settings
To localize a setting in the options menu, use `.title` and `.desc` for the name and description respectively.
All settings are defined in `arc9/client/cl_settings_menu.lua`, although you can also simply copy `base_en.lua`.