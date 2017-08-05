# This is an overview of the Json Format used for Pokemob Entries.

Note: All Boolean values are defaulted to False, unless stated otherwise.

## The pokemon object.
This object can have the following properties:
* name - String
* number - Integer
* special - String
* base - Boolean
* breed - Boolean - default - true
* starter - Boolean
* ridable - Boolean - default - true
* legend - Boolean
* hasShiny - Boolean - default - true
* gender - String
* genderBase - String
* stats - Object (StatsNode)
* moves - Object (MovesNode)
* body - Object (BodyNode)

name and number are required for every entry, as they are what define the entry.  Exactly 1 entry for each number has to have base true, and that will be defined as the "base" form, which is what will have a GenericPokemob# class generated for.

special is currently only used to define a form as a shadow form, if special is "shadow", then that entry will correspond to a shadow pokemob.

If breed is false, this mob will be blacklisted from breeding.
if starter is true, this mob will appear in the starter selection screen.
if ridable is false, then no matter the size, this mob will not be ridable.
if legend is true, then the config related to legendary spawn lvls will apply to this mob.
if hasShiny is false, then this mob will not be allowed to have the shiny state.

if gender is defined, it is to be "male" or "female", it will then register a gender form of the name "<genderBase> <gender>".  If gender is defined, genderBase must also be defined.

## StatsNode object - This contains most of the important defining information about the mob.
* evolutions - List of Objects (Evolution Objects)
* species - String - seperated by spaces, things with the same entries here can breed. these are our "egg groups"
* prey - String - species which will be hunted by this mob
* foodMat - String - expanded on below.
* specialEggRules - String - expanded on below.
* drops - List of Objects (Drop Objects)
* held - List of Objects (Drop Objects)
* lootTable - String - allows specifying a loot table for drops instead of the "drops" list.
* overwrite - Boolean - Whether existing spawns are cleared before loading these spawns.
* spawnRules - List of Objects (SpawnRule Objects)
* stats - Object (Stats)
* evs - Object (Stats)
* sizes - Object (Stats)
* types - Object (Stats)
* abilities - Object (Stats)
* mass - float - mass of the pokemob.
* captureRate - Integer - how hard it is to capture (lower number are harder)
* baseExp - Integer - base exp given on defeating
* baseFriendship - Integer - initial friendship on capture.
* expMode - String - [see here.](https://bulbapedia.bulbagarden.net/wiki/Experience#Relation_to_level)
* genderRatio - Integer - the sexe ratio of the Pokemon, 254=Only female, 255=no sexe, 0=Only male
* logics - Object (Stats)
* formItems - Object (Stats)
* megaRules - List of Objects (MegaRule Objects)
* movementType - String - default "normal", options: "flying", "floating", "water", "normal".
* interactions - List of Objects (Interaction Objects)
* shadowReplacements - String - not used atm
* hatedMaterials - String - Material this mob does not want to be in
* activeTimes - String - if specified, times not here the mob will sleep, values: "day", "night", "dusk", "dawn"

### SpawnRule - standardized object for whether a location is valid.  Also has extra variables when used for spawning.
spawning specific values:
* min - minimum number in a spawn group, default is 2
* max - maximum number in a spawn group, default is 4
* rate - chance of spawn succeeding if picked.
* level - minimum level of spawn, defaults to using config value instead.
* variance - variance in spawn levels, defaults to using config value instead.

generic values use for location matching:
* air - is air a valid material, defaults to true.
* water- is water a valid material, defaults to false.
* day - can it spawn at day - defaults to true.
* night - can it spawn at night - defaults to true.
* minLight - minimum light for spawn - defaults to 0 (no light)
* maxLight - maximum light for spawn - defaults to 1 (full light)
* biomes - names of specific biomes this can spawn in, separated by ","
* types - names of biome types this can spawn in, separated by ",", if the type does not exist, it makes it.
* biomesBlackList - specific biomes this cannot spawn in, even if other conditions match.
* typesBlackList - specific types this cannot spawn in, even if other conditions match.

### Stats Object.
This object can contain a map of various values, which values are needed depend on specific usage.
* evs, stats - values - hp, atk, def, spatk, spedf, spd - Integers.
* sizes - values - length, width, height - Floats.
* types - values - type1, type2 - Strings (names of the types)
* abilities - values - normal, hidden - allowed abilities, only 2 can be in each, separated by ","
* logics - values - fly, shoulder, dive, surf, stationary, dye - except dye are boolean, dye is "true#<default dye damage>
* formItems - values - forme - somewhat deprecated, should use interacts instead, see giratina for example.

### evolutions is a list of Evolution Objects, these contain the following members:
* clear - Boolean - whether this spawn rule overwrites an existing rule for the same name.
* name - String - Name of the entry this evolves to.
* level - Integer - Level that evolution occurs.
* priority - Integer - not currently implemented.
* location - Object (SpawnRule) - restriction on where the evolution occurs.
* animation - String - related to colour of the animation, not fully implemented.
* item - Object (Key) - specific Item needed for evolution
* item_preset - String - preset item for evolution, examples such as "thunderstone", "moonstone", etc
* time - String - "day" or "night", will only allow evolution at that time.
* trade - Boolean - Whether being traded is needed for evolution.
* rain - Boolean - requires it to be raining (minecraft rain or raindance rain)
* happy - Boolean - requires high happiness to evolve.
* sexe - String - "male" or "female" - only this gender can evolve.
* move - String - if specified, this move is needed to evolve.
* chance - Float - a chance of this evolution occurring, defaults to 1.

### foodMat - This is a list of alternate (not-berry) foods for the mob, separated by spaces.
Valid footMat options:
* light - the mob will regenerate hunger when in sunlight
* rock - the mob will eat stones to regenerate hunger (stone turns to cobblestone when eaten)
* electricity - the mob will regenerate hunger in the presence of redstone blocks.
* grass - the mob will eat grass-like plants to regenerate hunger
* water - the mob regenerates hunger when in water
* none - the mob never gets hungry.

### specialEggRules - List of custom children that this mob may have on breeding.
each egg rule is seperated by ";", and is of the following format:
<matesnumber or name>:<childA number or name>`<childB number or name>`...
This will result in a random child from the list when it mates with the given mate.

### MegaRule - used to define a mega evolution.
* name - name of the form to mega evolve to.
* preset - a preset for the type of evolution.
* move - an attack needed to mega evolve.
* ability - an ability needed to mega evolve.
* item - an item needed to hold to mega evolve.
* item_preset - a preset item to hold for mega evolution.

if preset starts with "Mega" then name can be null, and then will be "<base> <preset>", and item_preset will be automatically set to "<base><preset>" if it is null.  this allows easy defining of "standard" mega evolutions.

### Drop Objects. Key objects also use this format, but without the r value.
Drop Objects define a chance based item. they have the following valid values:
* id - the item id in standard form (ie minecraft:stick for a stick)
* n - number to drop
* d - damage value of the items
* r - probability of the drop succeeding.
* tag - nbt tag to apply to the item.

### Interact Objects - define what happens when this mob is right clicked.
male - Boolean - default true - whether males can interact this way.
female - Boolean - default true - whether females can interact this way.
key - Key - itemstack needed to be held for this interaction to occur.
Action - Object - defined below.

### Action - what actually happens on right clicking the mob.
values - set of action types, currently "type" and "forme", "forme" is only checked if "type": "forme"
drops - a list of drops for this action (only checked if "type" is not "forme")

## MovesNode
lvlupMoves - Object - a map of lvl(number) - moves (moves for same lvl separated by ","), this has same format as a Stats
misc - Object - Has a single member "moves" which is a list of extra moves this can learn (egg moves, TMs, etc), separated by ","
evolutionMoves - String - moves to learn on evolution, separated by ",".

## BodyNode
parts - list of Object (BodyPart) - not fully implemented.

### BodyPart - a part of a body, not fully implemented.
name - String - a unique name for this part.
offset - String - 3 floats to specify the location of this part, separated by ","
dimensions - two sets similar to offset, the two sets are separated by "->", this is how large the part is.