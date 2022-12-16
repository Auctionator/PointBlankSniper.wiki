# Easy Mode

A quick guide to adding a new item to the keys database (as I don't know when/if it will get updated).

Open the file `C:\Program Files (x86)\World of Warcraft\_retail_\WTF\[some numbers]\SavedVariables\PointBlankSniper.lua`.

Look for the line with `newKeys` on it.

Then search in the file from that point for the item ID you want to add to the database, if Point Blank Sniper (pbs) has seen it already it will be on the list. Copy the line(s) with the item ID on them and paste them into `[WoW Directory]\_retail_\Interface\AddOns\PointBlankSniper\Data\Main.lua` just after the line `itemKeyStrings = {`

Then in your wow client run the chat command `/dump time()`

Use the number that appears in your chat to replace the number in the `timestamp =` line at the top of the file.

Reload and pbs should process the new keys.

To scan for new item keys to add to the database run a blank mode sniper scan, and they should appear in the saved variables file you got the earlier lines from after a reload.

# Hard Mode
Each entry in the `[WoW Directory]\_retail_\Interface\AddOns\PointBlankSniper\Data\Main.lua` file is of this format:

```
itemID itemSuffix itemLevel battlePetSpeciesID
```

* `itemID`, can be determined by a quick internet search
* `itemSuffix`, usually 0, except for some gear, and hard to compute, easiest to borrow it from  another entry in the file of gear that's "of the" variant.
* `itemLevel`, for anything but gear this is the first level at which the item is usable at, for gear it is the item level.
* `battlePetSpeciesID`, usually 0, except when the item is a pet cage. In this case the `itemID` is `82800`, `itemSuffix` is 0, `itemLevel` is 1, and the value of `battlePetSpeciesID` is the pet's species id (obtainable by an internet search)

You will need to update the number on the `timestamp = ` line to a value given by the `/dump time()` chat command in-game.

# Features to assist

[This addon](https://github.com/plusmouse/KeysTooltips/releases/download/1.0/KeysTooltips-1.0.zip) will cause the tooltip of any shopping list entry in Auctionator to show how many keys are found matching the search term. Useful when you want to know if an item is currently supported.