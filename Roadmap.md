# 1. Engine

The engine is currently able to render terrain, with a chunk-like loading and rendering method. This allows for the loadingless rendering of an theoretically infinite world. The engine handles movable entities, with their intellect (a finite state automaton) that dictactes their behavior. This also includes dialogues as a user interface.

## 1.1. Structures

The engine needs a way to represent and store multi-tiles non-connex structures such as towns, villages, or dungeons. Those structures are static like the terrain but discrete like entities, which justifies the need for their specific representation.

Events such as player entering or leaving the structures should be added as monitorable.

## 1.2. Serialization

The engine needs a way to save and load the state of the game, which requires the definition of the saving format and the implementation of a serialization method for relevant game elements.

## 1.3. Miscellaneous

 - Add a fancy loading screen
 - Add the generation of a minimap surface
 - Add methods to animate the camera to emphasize a given position
 - Add tile-based features, such as non-walkable or damage-inflincting

# 2. Game Architecture

## 2.1. Graph Lore

The objective is to have a symbolic representation of the world the player evolves in. This representation will allow to frame the quest generation, while maintaining the lore coherence and giving the illusion of a well structured and deep world.

One would probably use a description logic similar to [OWL](//www.w3.org/2001/sw/wiki/OWL).

 - Define a class taxonomy (`City`, `Dwarf`, `LengendaryItem`, ...)
 - Define a set of relations (`livesIn`, `hasOccupation`, `hasGoal`)
 - Define reasoning rules (`isMayorOf |= livesIn`)

![Lore Graph](http://yohan.chalier.fr/files/lore-graph.png)

Careful though, those description systems work bad for event representation, which is a major part of the lore. This needs to be investigated.

Link to an existing ontology: [The Mana World Dragon Quest Ontology](http://ai.foi.hr/modelmmorpg/DragonOnto.owl) ([paper](https://bib.irb.hr/datoteka/780915.Okrea_uri_Konecki_-_2015_-_Specific_OWL-based_RPG_Ontology.pdf)).

## 2.2. Procedural Generation

### 2.2.1. World Generation

The world must be uniquely determined by an initial *seed* (i.e. ordering should not impact generation).

Biomes are generated thanks to *heatmaps* of climate variables (temperature and humidity), which are then classified into biomes. Local terrain variations are provided by other *heatmaps*, acting as a local seed provider where neighbor tiles have a high probability of having the same value, which ensures continuity.

![Biome Generation](https://github.com/ychalier/rolepy/raw/master/img/biomes.png)

NPC and structures generation remains to be done.

Different terrain forms such as roads (linking structures, and added to the symbolic comprehension of the world) or water streams (joining into lakes?) should be studied also.

### 2.2.2. Lore and Quests Generation

Probably the hardest (and most innovative) part of the game. Unlike terrain, lore depends on player actions, therefore on the ordering events occur. *Seed* has less importance here. The objective is to generate quests that integrate as much lore as possible.

For instance, quests may follow simple schemes where components are randomly determined regarding the lore. For instance, see [this](//donjon.bin.sh/fantasy/adventure/).

## 3. Textures

An original 32*32 tileset would be great to create, to reinforce the game personnality and avoid copyright infringements.
