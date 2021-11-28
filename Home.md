## Configuration
After loading the mod once, open up the `serverhats.json` file in the `config\` folder.  
You will be able to set a few parameters:

### "shiftClickEquipping"
A boolean value. When set to `false`, prevents an allowed item from getting equipped in a head slot when shift-clicking it.

By default, it is set to `false`.

### "dispenserEquipping"
A boolean value. When set to `true`, dispensers will equip allowed items directly to player's head.

By default, it is set to `true`

### "enchanting"
A boolean value. When set to `true`, allowed items can be enchanted with "Curse of Vanishing"
and "Curse of Binding" enchantments (To be consistent with other wearable items like mob heads
or carved pumpkins).

By default, it is set to `true`

### "allowAllItems"
A boolean value. When set to `true`, allows any item to be equipped to a head slot.

By default, it is set to `false`.  

### "allowedItems"
A list of items that are allowed to be equipped in a head slot. Ignored when "allowAllItems" is set to `true`.
Can contain any item IDs and item tags.

By default, it includes some items that have special rendering rules in vanilla Minecraft:  
```
"#banners",
"feather",
"end_rod",
"lightning_rod",
"spyglass",

"amethyst_cluster",
"large_amethyst_bud",
"medium_amethyst_bud",
"small_amethyst_bud",

"acacia_fence_gate",
"birch_fence_gate",
"dark_oak_fence_gate",
"jungle_fence_gate",
"oak_fence_gate",
"spruce_fence_gate",
"crimson_fence_gate",
"warped_fence_gate",
```

And some other ones I thought looked cool\funny:
```
"azalea",
"flowering_azalea",
"scaffolding",
"big_dripleaf",
"slime_block",
"honey_block",
"composter",
"glass",
"tinted_glass",
```

