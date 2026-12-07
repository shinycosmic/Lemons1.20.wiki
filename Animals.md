# Animals
This mod adds a bunch of animals for you to discover around the world. Each with their own behaviors, spawn locations, and a corresponding Holonet entry. Animals in this mod can be bred with a variety of methods and can be interacted with. 

## Animal Features
Each animal has a number of its real life behaviors translated ingame. ie: breeding behaviors, threats, panics, territoriality, schooling, defensive behaviors, and sleeping.

Each Animal has an internal 'boldness' factor. This factor determines whether or not they will be more or less likely to perform defensive behaviors when a player interacts with them. 

Note: For zoo building purposes, you are able to turn off their panic/flee/aggressive behaviors via a config if you wish. Or you can feed animals to "pacify" them (also configurable)

### Size Variations
Most animals exhibit size variations. The internal method to determine the size range was done by taking the minimum recorded adult size as a lower bound parameter, the maximum recorded adult size as an upper bound parameter and a mode for the common recorded adult size and getting a multiplier out of a function. The curve is thus centered around the common size and can be skewed in one direction or the other.

