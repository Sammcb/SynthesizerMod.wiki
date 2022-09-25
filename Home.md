# Synthesize

## About

A mod about rediscovering the most powerful block in Minecraft. Learn to manipulate sound waves and convert them into any item you want!

## Items

### Echo Star

<img width="54" alt="echo_star" src="https://user-images.githubusercontent.com/6313992/192170375-b0c86067-d03b-44ea-8198-5472396d1f04.png">

*Strange sounds emanate from it*

Combining Echo Shards with the destructive force of a Nether Star. What could go wrong?

#### Recipe

<img width="350" alt="echo_star_recipe" src="https://user-images.githubusercontent.com/6313992/192170383-492802f7-e53e-41e2-acb7-bb415f0b9815.png">

### Echo Flower

<img width="54" alt="echo_flower" src="https://user-images.githubusercontent.com/6313992/192170495-528c904c-c9bb-484a-8297-133d7a5a70fb.png">

*A mysterious flower. Cannot be planted*

The living, growing embodiment of teleportation, the Chorus Flower, takes a new shape when interacting with the strange sound vibrations emanating from Echo Shards.

#### Recipe

<img width="350" alt="echo_flower_recipe" src="https://user-images.githubusercontent.com/6313992/192170609-dd3940f5-a7cf-47b7-9c19-7a0a2cc47dd7.png">

### Echo Ingot

<img width="54" alt="echo_ingot" src="https://user-images.githubusercontent.com/6313992/192170615-95ff5877-e2db-4ca7-b957-3a5527f06107.png">

*Metal wrapped in sound*

Forging a new metal from the block of ancient debris and solidified sound.

#### Recipe

<img width="377" alt="echo_ingot_recipe" src="https://user-images.githubusercontent.com/6313992/192170674-a3cd1a83-977b-448b-87a7-a23abdc6e0fb.png">

### Tuner

<img width="54" alt="tuner" src="https://user-images.githubusercontent.com/6313992/192170696-03e79b4b-cfad-4e5f-a4e9-cf037cd79d65.png">

*Interact with the Synthesizer while sneaking to cycle the amount it generates every `n` tick(s) (see [config](#config))*

A tool to warp, shape, and weave sound.

#### Recipe

<img width="350" alt="tuner_recipe" src="https://user-images.githubusercontent.com/6313992/192170743-1ee91bf3-a11f-4e8f-b4bf-4bdebb60a368.png">

## Blocks

### Echo Block

<img width="54" alt="echo_block" src="https://user-images.githubusercontent.com/6313992/192170752-d10cde6b-7aa2-4d6e-8889-d24d77dccd82.png">

*It hums softly*

A pulsating, living metal.

#### Recipe

<img width="350" alt="echo_block_recipe" src="https://user-images.githubusercontent.com/6313992/192170818-65c9af78-5b83-470e-ad7b-59bfc2759fc9.png">

### Synthesizer

<img width="54" alt="synthesizer" src="https://user-images.githubusercontent.com/6313992/192170822-4ec72f02-8b37-4c39-9b86-36afa6eb767f.png">

*Use an item on the block to start synthesizing it. Requires an air block below to synthesize items. Can be toggled with redstone. Place a carpet on top to silence the sound effects*

The most powerful device. Produces `x` amount of items every `n` ticks, where `x` is determined by the tier and `n` is determined by the delay (see [config](#config)).

#### Recipe

<img width="350" alt="synthesizer_recipe" src="https://user-images.githubusercontent.com/6313992/192170886-f96709cf-b39d-43be-9b2f-92ef6373e0ea.png">

## Config

The mod is extremely configurable!

This is the default config:
```json
{
	"allow": false,
	"items": [],
	"tiers": {
		"wood": 1,
		"copper": 4,
		"iron": 8,
		"gold": 16,
		"diamond": 32,
		"netherite": 64
	},
	"delay": 20
}
```

* `allow` specifies whether the `items` list is an allowlist or a denylist
* `items` is a list of either allowed or disallowed items. Can accept item IDs (i.e. `"minecraft:diamond"`) or tags (i.e. `"#minecraft:logs"`)
* `tiers` is a dictionary corresponding to the `tier` values of the [Synthesizer block](#synthesizer). Setting a tier's value to less than 1 disables the tier (except for wood, which will default to `1`)
* `delay` is the number of ticks it takes to generate `n` items (where `n` is the amount determined by the tier). There are `20` ticks per second
