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
* species - String
* prey - String
* foodMat - String
* specialEggRules - String
* drops - List of Objects (Drop Objects)
* held - List of Objects (Drop Objects)
* lootTable - String
* overwrite - Boolean
* spawnRules - List of Objects (SpawnRule Objects)
* stats - Object (Stats)
* evs - Object (Stats)
* sizes - Object (Stats)
* types - Object (Stats)
* abilities - Object (Stats)
* mass - float
* captureRate - Integer
* baseExp - Integer
* baseFriendship - Integer
* expMode - String
* genderRatio - Integer
* logics - Object (Stats)
* formItems - Object (Stats)
* megaRules - List of Objects (MegaRule Objects)
* movementType - String
* interactions - List of Objects (Interaction Objects)
* shadowReplacements - String
* hatedMaterials - String
* activeTimes - String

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

TODO finish this.