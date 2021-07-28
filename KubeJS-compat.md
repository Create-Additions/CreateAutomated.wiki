## Picking and extracting recipes

```js
// kubejs/server_scripts/script.js
onEvent('recipes', event => {
	// This creates a recipe for extracting 30 netherrack from obsidian, dealing 304 damage and taking an hour to mine at 128 RPM
	event.recipes.createautomated.extracting("minecraft:obsidian", "minecraft:netherrack")
            .drillDamage(304)
             // either 2 integers, in which case it will give a random amount between them, or 1 integer in which case it will always give this many
            .ore(30)
             // options: 
             // requiredProgressTicks, requiredProgressSeconds, requiredProgressMinutes
            .requiredProgressMinutes(128, 60) 

	event.recipes.createautomated.picking("minecraft:diamond_block", Item.of("minecraft:diamond")
	    .withChance(0.5)
	    .withCount(64))
})
```