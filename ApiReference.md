# LineageAI API Reference

Every Blueprint node, event, struct, enum and setting of LineageAI 1.0. The descriptions are the same text as the tooltips in the editor.

- **Finding a node:** right-click in a Blueprint graph and type its name. The plugin's nodes are under **LineageAI** in the menu.
- **Subsystems:** most nodes need a subsystem as their *Target*. Drag from the Target pin and type the subsystem's name, or add **Get Game Instance Subsystem** (LLM, Database) or **Get World Subsystem** (Population, Memory, Location Registry) and pick the class.
- **Pure** nodes have no white execution pins; they run when their output is used. **Callable** nodes run when execution reaches them. **Async ('And Wait')** nodes continue on their *On Success* or *On Failure* pin when the work is done.
- **Types:** *(object)* is an object reference, *Array of* a list. A struct (for example *Character Data*) is described under *Structs* below; use **Break** and **Make** nodes for its fields.

The [User Guide](UserGuide.md) explains how the systems work together, and the [Tutorial](Tutorial.md) builds a game with them step by step.

## Contents

- [LineageAI LLM Subsystem](#lineageai-llm-subsystem)
- [LineageAI Population Subsystem](#lineageai-population-subsystem)
- ['And Wait' nodes: simulation](#and-wait-nodes-simulation)
- [LineageAI Memory Subsystem](#lineageai-memory-subsystem)
- ['And Wait' nodes: generated events](#and-wait-nodes-generated-events)
- [LineageAI Database Subsystem](#lineageai-database-subsystem)
- [LineageAI Character Component](#lineageai-character-component)
- [Request Dialogue Task (returned by Request Chat With Character)](#request-dialogue-task-returned-by-request-chat-with-character)
- [LineageAI Location Registry](#lineageai-location-registry)
- [Lineage Location Actor](#lineage-location-actor)
- [Blueprint library (no target needed)](#blueprint-library-no-target-needed)
- [LineageAI Settings](#lineageai-settings)
- [LineageAI Knowledge Condition](#lineageai-knowledge-condition)
- [LineageAI Database Browser](#lineageai-database-browser)
- [Events (delegates)](#events-delegates)
- [Structs](#structs)
- [Enums](#enums)
- [Settings](#settings)

---

## LineageAI LLM Subsystem

Runs the local language model (llama.cpp) that writes NPC dialogue, memories and choices. One per game instance: get it with Get Game Instance Subsystem. Call Start Backend once, early (e.g. when the main menu opens).

**How to get it:** add **Get Game Instance Subsystem** and pick *LineageAI LLM Subsystem* as its class (or right-click and type "LineageAI LLM Subsystem").

#### Start Backend

*Callable* · menu: LineageAI › Model

Loads the chat model and the embedding model in the background. Takes a few seconds; the first start after installing can take up to a minute while antivirus software checks the DLLs. On Backend State Changed reports the result; Get Model State and Get Model Error can be asked at any time. Calling it again while the model is loading or loaded does nothing (when loaded, On Backend State Changed fires again), so a game mode's BeginPlay may call it on every level load. To load with changed settings, call Stop Backend first.

Note: Uses the Model settings in Project Settings > Plugins > LineageAI Settings.

#### Stop Backend

*Callable* · menu: LineageAI › Model

Unloads the models and frees their VRAM and RAM. Queued requests fail; NPCs stay silent until Start Backend is called again.

#### Get Model State

*Pure* · menu: LineageAI › Model

Whether the dialogue model is stopped, loading, ready or failed. Widgets created after loading can ask this instead of waiting for On Backend State Changed.

| Output | Type | Description |
|---|---|---|
| Return Value | Lineage Model State |  |

#### Get Model Error

*Pure* · menu: LineageAI › Model

Why the model could not be loaded, as a sentence you can show on screen (e.g. "Chat model not found: …").

| Output | Type | Description |
|---|---|---|
| Return Value | String | Empty unless Get Model State is Failed. |

#### Get Model Placement

*Pure* · menu: LineageAI › Model

Where the dialogue model runs: all on the GPU, split between GPU and CPU, or CPU only. Not Loaded until the model is ready.

| Output | Type | Description |
|---|---|---|
| Return Value | Lineage Model Placement |  |

#### Get Model Placement Text

*Pure* · menu: LineageAI › Model

Get Model Placement as words for an options menu: "GPU", "GPU and CPU", "CPU" or "not loaded".

| Output | Type | Description |
|---|---|---|
| Return Value | String |  |

#### Get Active Chat Model

*Pure* · menu: LineageAI › Model

File name of the loaded chat model, e.g. gemma-4-12b-it-IQ4_XS.gguf (empty while no model is loaded).

| Output | Type | Description |
|---|---|---|
| Return Value | String |  |

#### Is Using Light Chat Model

*Pure* · menu: LineageAI › Model

True when the Light Chat Model was loaded because the Chat Model would not run entirely on the GPU.

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean |  |

#### Is Generating Tokens

*Pure* · menu: LineageAI › Model

True while the model writes an NPC reply or condenses a long conversation.

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean |  |

#### Get Active World Data Asset

*Pure* · menu: LineageAI › Debug

Debug: the world data asset the model uses for world context and samplers (set by the population subsystem when a simulation starts or loads; empty before).

| Output | Type | Description |
|---|---|---|
| Return Value | LineageAI World Data Asset (object) |  |

#### Get KV Cache Usage

*Pure* · menu: LineageAI › Debug

Debug: how full the model's context (KV cache) is, in tokens.

| Output | Type | Description |
|---|---|---|
| Out Used Tokens | Integer | Tokens in the cache now. |
| Out Max Tokens | Integer | The Context Size setting. |

#### Events

Bind them with **Bind Event to …** (drag from the target and type the event's name), or click **+** next to the event on a component or widget variable.

| Event | Parameters | When it fires |
|---|---|---|
| On Backend State Changed | Is Ready (Boolean) | Fires when the model finished loading (true) and when it failed or was stopped (false). Get Model Error says why it failed. |
| On Token Generation State Changed | Is Generating (Boolean) | Fires when the model starts (true) and stops (false) writing an NPC reply, e.g. to show a "thinking" indicator. |

---

## LineageAI Population Subsystem

The simulated population of a world: characters, families, the calendar, the daily life simulation, saving and loading. One per world: get it with Get World Subsystem. Long operations (new simulation, load, save, time skips) run one after another in the background; On Async Operation Finished reports each one, or use the "… And Wait" nodes.

**How to get it:** add **Get World Subsystem** and pick *LineageAI Population Subsystem* as its class (or right-click and type "LineageAI Population Subsystem").

#### Unload Simulation

*Callable* · menu: LineageAI › Advanced

Advanced: drops the whole population from memory, closes the save and stops the language model, then frees memory.

Note: Use it when leaving a LineageAI world for a level without one. Queued background jobs are dropped; save first.

#### Is Busy

*Pure* · menu: LineageAI › Simulation

True while a background operation runs or waits in the queue (new simulation, load, save, time skip, storing a conversation's memory).

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean |  |

Note: Don't add, change or remove characters while it is true: the background job works on its own copy and would overwrite the change.

#### Get Current Time Context

*Pure* · menu: LineageAI › Time

The time as NPCs are told it: the registered time provider's text, or Get Timestamp when none is registered.

| Output | Type | Description |
|---|---|---|
| Return Value | String |  |

#### Get Timestamp

*Pure* · menu: LineageAI › Time

The time as "DD/MM/YYYY HH:MM" in the world's calendar, whatever time provider is registered.

| Output | Type | Description |
|---|---|---|
| Return Value | String |  |

Note: Every stored record (life events, conversation summaries, daily events) is stamped with it, so it can be read back as a date.

#### Get Current Date

*Pure* · menu: LineageAI › Time

Today's date in the world's calendar.

| Output | Type | Description |
|---|---|---|
| Return Value | Lineage Game Date |  |

#### Register Time Provider

*Callable* · menu: LineageAI › Time

Lets your game word the time NPCs are told ("late afternoon on market day"). Dates in memories still use Get Timestamp.

| Input | Type | Description |
|---|---|---|
| Provider | Lineage Time Provider | A function or event that returns the text; called whenever an NPC needs the time. |

#### Advance Clock

*Callable* · menu: LineageAI › Time

Moves the world's clock forward. Call it from your game's time of day (e.g. a few minutes per tick).

| Input | Type | Description |
|---|---|---|
| Minutes to Add | Integer | In-game minutes, in the world calendar's hour length. |

Note: At each midnight the day's logs become day digests, birthdays make characters older, and the day's deaths, marriages and births are rolled; each then happens at its own minute of the day as the clock passes it. New Year only changes the year. A jump of an hour or more is a time skip: a conversation the player just stepped away from is archived now, not continued after it.

#### Advance Time Async

*Callable* · menu: LineageAI › Simulation

[Async] Simulates whole years in the background (a time skip): deaths, marriages and births on random days of each year, then one database write. The date moves on by that many years; ages follow the birth dates. A conversation the player just stepped away from is archived first, and the simulation waits until its memory is stored.

| Input | Type | Description |
|---|---|---|
| Years to Advance | Integer | The number of years to simulate (at least 1). Default: `1`. |

Note: On Async Operation Finished reports Simulation when done. Or use Advance Time And Wait.

#### Start New Simulation (Full Settings)

*Callable* · menu: LineageAI › Simulation

[Async] Creates a new save with a complete settings struct: founder families, then the given years of history. Most games use Start New Simulation (Overrides) instead, which starts from the world data asset's defaults.

| Input | Type | Description |
|---|---|---|
| In World Data Asset | LineageAI World Data Asset (object) | The world's data asset (places, name and trait tables, defaults). Required. |
| User Override Settings | Lineage Simulation Settings | The complete simulation settings to use, e.g. a copy of the asset's Simulation Defaults with your changes. |
| Save Name | String | The save's file name in Saved/LineageAI/DB (".db" is added if missing). An existing save of that name is replaced. Default: `NewSave.db`. |
| Founder Families | Integer | The number of couples the village starts with. Default: `4`. |
| Simulation Years | Integer | Years of history simulated before play starts; 0 starts with the founders only. Default: `50`. |

Note: On Async Operation Finished reports Simulation when the history is done (Generation with 0 years, or Generation false on failure).

#### Start New Simulation (Overrides)

*Callable* · menu: LineageAI › Simulation

[Async] Creates a new save from the world data asset's defaults plus the overrides you tick: founder families, then the given years of history.

| Input | Type | Description |
|---|---|---|
| In World Data Asset | LineageAI World Data Asset (object) | The world's data asset (places, name and trait tables, defaults). Required. |
| Overrides | Lineage Simulation Settings Override | Only fields with their Override box ticked replace the asset's defaults. |
| Save Name | String | The save's file name in Saved/LineageAI/DB (".db" is added if missing). An existing save of that name is replaced. Default: `NewSave.db`. |
| Founder Families | Integer | The number of couples the village starts with. Default: `4`. |
| Simulation Years | Integer | Years of history simulated before play starts; 0 starts with the founders only. Default: `50`. |

Note: On Async Operation Finished reports Simulation when the history is done (Generation with 0 years, or Generation false on failure). Or use Start New Simulation And Wait.

#### Load Simulation Async

*Callable* · menu: LineageAI › Simulation

[Async] Loads a save: characters, memories, world flags, the date and the settings.

| Input | Type | Description |
|---|---|---|
| In World Data Asset Override | LineageAI World Data Asset (object) | Optional. Empty: the world data asset stored in the save is used. |
| Save Name | String | The save's file name in Saved/LineageAI/DB. Empty: the Database subsystem's Active Save Name. |

Note: On Async Operation Finished reports Load when done. Or use Load Simulation And Wait.

#### Save Simulation Async

*Callable* · menu: LineageAI › Simulation

[Async] Writes everything that changed since the last save into the save file.

| Input | Type | Description |
|---|---|---|
| Save Name | String | The save the world was started or loaded from; empty for that save. Another name fails (a save writes only what changed, so it must go into the file that holds the rest); to keep a copy, copy the file in Saved/LineageAI/DB. |

Note: A conversation the player just stepped away from is archived first, and the save waits until its memory is stored (a second or two on the GPU), so the save contains it. On Async Operation Finished reports Save when done. Or use Save Simulation And Wait.

#### Apply Simulation Modifier

*Callable* · menu: LineageAI › Simulation

Changes some simulation rates during play (e.g. a plague raises mortality, a famine lowers births).

| Input | Type | Description |
|---|---|---|
| Modifier | Lineage Simulation Settings Override | The fields to change. |
| Persist to Database | Boolean | True: written into the open save now, so it also holds after loading. Default: `true`. |

Note: Only fields whose Override box is ticked change; the rest keep their current values.

#### Update Simulation Settings

*Callable* · menu: LineageAI › Advanced

Advanced: replaces all simulation settings at once and reloads the name and trait tables.

| Input | Type | Description |
|---|---|---|
| New Settings | Lineage Simulation Settings | The complete replacement. |
| Persist to Database | Boolean | True: written into the open save now. Default: `true`. |

Note: Prefer Apply Simulation Modifier for changing rates. Call only while Is Busy is false.

#### Get Simulation Settings

*Pure* · menu: LineageAI › Simulation

The simulation settings in use: the world data asset's defaults with the overrides and modifiers applied.

| Output | Type | Description |
|---|---|---|
| Return Value | Lineage Simulation Settings |  |

#### Add Character

*Callable* · menu: LineageAI › Characters

Adds a character you made (e.g. with Create Character) to the living population. Saved with the next save.

| Input | Type | Description |
|---|---|---|
| Character | Character Data | The complete character, with a new ID. |

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean | False if a character with this ID already exists. |

#### Update Character

*Callable* · menu: LineageAI › Characters

Replaces a character's data with an edited copy (from Get Character). Saved with the next save.

| Input | Type | Description |
|---|---|---|
| Updated Character Data | Character Data | The edited character; its ID says which one. |
| Write to DB | Boolean | True: also written into the save file now (slower; use false when changing many characters). Default: `true`. |

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean | True if the character was found. |

#### Remove Character

*Callable* · menu: LineageAI › Advanced

Advanced: drops a living character from memory without killing them; the save keeps them. To let a character die, use Kill Character.

| Input | Type | Description |
|---|---|---|
| ID | Guid | The character. |

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean | True if the character was in memory. |

#### Get Character

*Pure* · menu: LineageAI › Characters

A character's data, living or dead (dead ones are read from the save when needed).

| Input | Type | Description |
|---|---|---|
| ID | Guid | The character. |

| Output | Type | Description |
|---|---|---|
| Out Character | Character Data | The character's data. |
| Return Value | Boolean | True if the character exists. |

#### Birth Child

*Callable* · menu: LineageAI › Characters

A child of two living characters is born today: traits inherited from both, a name from the world's name tables, the father's surname, family links. The parents, grandparents and siblings hear of it through their daily log.

| Input | Type | Description |
|---|---|---|
| Mother ID | Guid | The mother; the child's culture tag is hers. |
| Father ID | Guid | The father; the child takes his surname. |

| Output | Type | Description |
|---|---|---|
| Return Value | Guid | The child's ID, or an invalid ID if a parent is missing, not alive, or a background job is running. |

#### Kill Character

*Callable* · menu: LineageAI › Characters

The character dies today: removed from the living, the spouse widowed, close family told through their daily log. Saved with the next save. Remove or hide the character's actor in On Character Died.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | A living character. |
| Cause | String | Optional, added to what the family hears, e.g. "a fever". |

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean | False if the character is not alive or a background job is running. |

#### Marry Characters

*Callable* · menu: LineageAI › Characters

Marries two characters today. The second takes the first's surname; both families hear of it through their daily log.

| Input | Type | Description |
|---|---|---|
| Character ID1 | Guid | The first partner. |
| Character ID2 | Guid | The second partner. |
| Write to DB | Boolean | True: also writes both characters into the save file now; otherwise they are saved with the next save. Default: `true`. |

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean | True if both characters exist, are alive and unmarried. |

#### Divorce Character

*Callable* · menu: LineageAI › Characters

Ends a marriage: both partners become unmarried.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | One of the partners. |
| Write to DB | Boolean | True: also writes both characters into the save file now. Default: `true`. |

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean | True if the character was found and married. |

#### Find Siblings

*Pure* · menu: LineageAI › Characters

Everyone who shares a parent with the character (half-siblings included).

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |

| Output | Type | Description |
|---|---|---|
| Return Value | Array of Guid | The siblings' IDs. |

#### Add Sibling

*Callable* · menu: LineageAI › Characters

Adds a sibling to a character's Siblings list, for families you build yourself.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |
| Sibling ID | Guid | The sibling to add. |
| Write to DB | Boolean | True: also written into the save file now. Default: `true`. |

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean | True if both characters exist. |

#### Get Character Profile

*Callable* · menu: LineageAI › Characters

A character with their close family in one struct: spouse (or late spouse), parents, children, siblings, and yesterday's digest. Use it for character sheets and family trees.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |

| Output | Type | Description |
|---|---|---|
| Out Profile | Character Profile | The character and their family. |
| Return Value | Boolean | True if the character exists. |

#### Get Player Acquaintance

*Pure* · menu: LineageAI › Characters

How well a character remembers the player today: Stranger, Faint, Clear or Close, the familiarity, the days since the last talk, and the player's name as the character remembers it. NPCs forget the player over time unless they talked often (see the User Guide).

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |

| Output | Type | Description |
|---|---|---|
| Out Acquaintance | Lineage Player Acquaintance | What the character remembers of the player. |
| Return Value | Boolean | True if the character exists. |

#### Set Character Custom Data

*Callable* · menu: LineageAI › Characters

Stores your own value on a character, e.g. a quest state or a reputation. Saved with the character.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |
| Key | String | Your name for the value. Avoid the plugin's own keys (Occupation, BirthDate, PlayerFamiliarity, Knows:…). |
| Value | String | The text to store; numbers as text. |

#### Get Character Custom Data

*Pure* · menu: LineageAI › Characters

Reads a value stored with Set Character Custom Data.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |
| Key | String | The value's name. |

| Output | Type | Description |
|---|---|---|
| Return Value | String | The stored text, or empty if there is none. |

#### Set Character Occupation

*Callable* · menu: LineageAI › Characters

Sets the character's occupation. NPCs mention it and it shapes where they go (the places' affinity occupations).

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |
| Occupation | String | E.g. "Blacksmith". Empty clears it. |

#### Get Character Occupation

*Pure* · menu: LineageAI › Characters

The character's occupation.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |

| Output | Type | Description |
|---|---|---|
| Return Value | String | The occupation, or empty if none is set. |

#### Set World Data Asset

*Callable* · menu: LineageAI › World

Sets the world data asset before a simulation is started or loaded, e.g. to show its places or occupations in a menu.

| Input | Type | Description |
|---|---|---|
| In Asset | LineageAI World Data Asset (object) | The world's data asset. |

Note: Starting or loading a simulation sets it too.

#### Get World Data Asset

*Pure* · menu: LineageAI › World

The world data asset in use (set by starting or loading a simulation, or Set World Data Asset).

| Output | Type | Description |
|---|---|---|
| Return Value | LineageAI World Data Asset (object) |  |

#### Get Available Location Options

*Pure* · menu: LineageAI › World

The places of the world data asset in use. Empty when none is set.

| Output | Type | Description |
|---|---|---|
| Return Value | Array of Lineage AILocation Option |  |

#### Get Available Occupations

*Pure* · menu: LineageAI › World

The occupations of the world data asset in use. Empty when none is set.

| Output | Type | Description |
|---|---|---|
| Return Value | Array of String |  |

#### Get Character Count

*Pure* · menu: LineageAI › Characters › Queries

The number of living characters.

| Output | Type | Description |
|---|---|---|
| Return Value | Integer |  |

#### Get Population Stats

*Pure* · menu: LineageAI › Characters › Queries

Counts of the living population: adults and children, married, by gender, by age decade and by trait.

| Output | Type | Description |
|---|---|---|
| Return Value | Population Stats | The statistics. |

#### Find Characters with Traits

*Pure* · menu: LineageAI › Characters › Queries

Living characters with all (And) or any (Or) of the traits.

| Input | Type | Description |
|---|---|---|
| Trait IDs | Array of Name | The traits' row names. |
| Query Logic | Lineage Trait Query Logic | And: every trait is needed. Or: one is enough. |

| Output | Type | Description |
|---|---|---|
| Return Value | Array of Character Data | The characters. |

#### Find Characters by Criteria

*Pure* · menu: LineageAI › Characters › Queries

Living characters matching a filter: name, age range, gender, required and excluded traits, spawned or not.

| Input | Type | Description |
|---|---|---|
| Criteria | Character Query Criteria | The filter; only the parts you switch on apply. |

| Output | Type | Description |
|---|---|---|
| Return Value | Array of Character Data | The characters. |

#### Get Trait Display Name

*Pure* · menu: LineageAI › Characters › Queries

The name to show the player for a trait: its Display Name in the trait table, for example "Balding" for HairColor_Bald.

| Input | Type | Description |
|---|---|---|
| Trait ID | Name | The trait's row name, as in a character's Traits. |

| Output | Type | Description |
|---|---|---|
| Return Value | Text | The display name; the row name itself when the trait is unknown or has no display name. |

#### Clear Population

*Callable* · menu: LineageAI › Advanced

Advanced: empties the population in memory (living and dead) without touching the save. Starting or loading a simulation does this itself.

#### Assign Starting Traits

*Callable* · menu: LineageAI › Advanced

Advanced: gives a new character random starting traits under the trait group rules (the simulation does this for everyone it creates).

| Output | Type | Description |
|---|---|---|
| Out Character | Character Data | The character to fill. |
| Return Value | Boolean | True if traits were assigned. |

#### Add Life Event

*Callable* · menu: LineageAI › Memory

Adds a lasting event to the character's life story ("Survived the great flood"). NPCs remember and mention life events.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |
| Event | String | The event, as a short sentence about the character. |
| Time Override | String | Optional date as "DD/MM/YYYY HH:MM"; empty: now. |

#### Add Conversation Summary

*Callable* · menu: LineageAI › Memory

Adds a summary of a conversation with the player to the character's memory. Conversations held through the character component are summarized automatically; use this for scripted scenes.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |
| Summary | String | The memory, from the character's point of view ("They asked you about the old mill."). |
| Time Override | String | Optional date as "DD/MM/YYYY HH:MM"; empty: now. |

#### Add Daily Event

*Callable* · menu: LineageAI › Memory

Adds something that happened to the character today ("Sold three horses at the market."). NPCs talk about their day.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |
| Event | String | The event, as a short sentence. |

Note: At midnight the day's events and places become one day digest, which NPCs remember for a while (see Memory Archive Retention Days). An event identical to the previous one is skipped.

#### Record Place Visit

*Callable* · menu: LineageAI › Memory

Notes that the character came to a place today; it becomes part of the day digest at midnight. The Arrive At Goal task calls it.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |
| Place Name | String | The place's display name. |

#### Get Day Digest

*Callable* · menu: LineageAI › Memory

What the character remembers of one day: the events and places of that day in one line.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |
| Game Day | Integer | The day's number: Get Day Number of a date (today: Get Current Date; yesterday: today's number minus 1). |

| Output | Type | Description |
|---|---|---|
| Return Value | String | Empty if nothing was recorded that day. |

#### Request Major Life Event

*Callable* · menu: LineageAI › Memory

Has the language model write a lasting milestone for the character, based on a trait, and adds it to their life events. Runs in the background.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |

#### Request Daily Event

*Callable* · menu: LineageAI › Memory

Has the language model write an everyday event for the character and adds it to their day. Runs in the background.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |

#### Properties

| Property | Type | Description |
|---|---|---|
| World Year | Integer | The current year of the world's calendar. Read only; the clock moves with Advance Clock and Advance Time Async. |
| World Month | Integer | The current month (1 = the calendar's first month). |
| World Day | Integer | The current day of the month (from 1). |
| World Hour | Integer | The current hour (0 to the calendar's hours per day - 1). |
| World Minute | Integer | The current minute (0 to the calendar's minutes per hour - 1). |

#### Events

Bind them with **Bind Event to …** (drag from the target and type the event's name), or click **+** next to the event on a component or widget variable.

| Event | Parameters | When it fires |
|---|---|---|
| On Async Operation Finished | Job Type (Lineage Job Type), Success (Boolean), Message (String) | Fires when a background operation (new simulation, load, save, time skip) finished, with its type, success and a message. |
| On Character Died | Character ID (Guid) | A character died during play. Spawned actors of that character should react (e.g. be removed). |
| On Character Born | Character ID (Guid) | A child was born during play. |
| On Characters Married | First Character ID (Guid), Second Character ID (Guid) | Two characters married during play. |

---

## 'And Wait' nodes: simulation

Blueprint nodes that start a long simulation operation and continue on On Success or On Failure when it is done: Start New Simulation And Wait, Load Simulation And Wait, Save Simulation And Wait, Advance Time And Wait. Each waits for its own operation, also when others are queued before it. On Async Operation Finished still fires as well.

#### Start New Simulation And Wait

*Async ('And Wait')* · menu: LineageAI › Simulation

Creates a new save from the world data asset's defaults plus the overrides you tick, simulates its history, and continues when it is done.

| Input | Type | Description |
|---|---|---|
| World Data Asset | LineageAI World Data Asset (object) | The world's data asset (places, name and trait tables, defaults). Required. |
| Overrides | Lineage Simulation Settings Override | Only fields with their Override box ticked replace the asset's defaults. |
| Save Name | String | The save's file name in Saved/LineageAI/DB (".db" is added if missing). An existing save of that name is replaced. Default: `NewSave.db`. |
| Founder Families | Integer | The number of couples the village starts with. Default: `4`. |
| Simulation Years | Integer | Years of history simulated before play starts; 0 starts with the founders only. Default: `50`. |

| Output | Type | Description |
|---|---|---|
| On Success | exec pin: Message (String) | The operation finished. Message describes the result. |
| On Failure | exec pin: Message (String) | The operation failed. Message says why. |

#### Load Simulation And Wait

*Async ('And Wait')* · menu: LineageAI › Simulation

Loads a save and continues when it is loaded.

| Input | Type | Description |
|---|---|---|
| World Data Asset Override | LineageAI World Data Asset (object) | Optional. Empty: the world data asset stored in the save is used. |
| Save Name | String | The save's file name in Saved/LineageAI/DB. Empty: the Database subsystem's Active Save Name. |

| Output | Type | Description |
|---|---|---|
| On Success | exec pin: Message (String) | The operation finished. Message describes the result. |
| On Failure | exec pin: Message (String) | The operation failed. Message says why. |

#### Save Simulation And Wait

*Async ('And Wait')* · menu: LineageAI › Simulation

Saves everything that changed and continues when the save is written. A conversation the player just left is stored first.

| Input | Type | Description |
|---|---|---|
| Save Name | String | The save the world was started or loaded from; empty for that save. Another name fails: a save writes only what changed, so it must go into the file that holds the rest. To keep a copy, copy the file in Saved/LineageAI/DB. |

| Output | Type | Description |
|---|---|---|
| On Success | exec pin: Message (String) | The operation finished. Message describes the result. |
| On Failure | exec pin: Message (String) | The operation failed. Message says why. |

#### Advance Time And Wait

*Async ('And Wait')* · menu: LineageAI › Simulation

Simulates whole years (a time skip) and continues when they are done. A conversation the player just left is stored first.

| Input | Type | Description |
|---|---|---|
| Years to Advance | Integer | The number of years to simulate (at least 1). Default: `1`. |

| Output | Type | Description |
|---|---|---|
| On Success | exec pin: Message (String) | The operation finished. Message describes the result. |
| On Failure | exec pin: Message (String) | The operation failed. Message says why. |

---

## LineageAI Memory Subsystem

What an NPC remembers during a conversation. For every player line the main model says what to look up, C++ walks the family graph, an embedding model on the CPU searches the NPC's memories by meaning, the main model picks the matches, and C++ decides what may be said. The note goes into that turn's private context and stays in the history, so the conversation remains append-only for the KV cache.

**How to get it:** add **Get World Subsystem** and pick *LineageAI Memory Subsystem* as its class (or right-click and type "LineageAI Memory Subsystem").

#### Set World Flag

*Callable* · menu: LineageAI › Knowledge

Sets a world flag: a story state such as "the mine collapsed" or "the thief was caught". Saved with the simulation. Knowledge entries and secret memories unlock on flags.

| Input | Type | Description |
|---|---|---|
| Flag | Gameplay Tag | Any gameplay tag, e.g. Quest.Mine.Collapsed. |

#### Clear World Flag

*Callable* · menu: LineageAI › Knowledge

Clears a world flag; what it unlocked is locked again.

| Input | Type | Description |
|---|---|---|
| Flag | Gameplay Tag |  |

#### Has World Flag

*Pure* · menu: LineageAI › Knowledge

True if the world flag is set.

| Input | Type | Description |
|---|---|---|
| Flag | Gameplay Tag |  |

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean |  |

#### Get World Flags

*Pure* · menu: LineageAI › Knowledge

Every world flag that is set.

| Output | Type | Description |
|---|---|---|
| Return Value | Gameplay Tag Container |  |

#### Grant Knowledge

*Callable* · menu: LineageAI › Knowledge

Lets one NPC know a knowledge entry regardless of the entry's audience, e.g. after the player told them. Unlock conditions still apply. Saved with the character.

| Input | Type | Description |
|---|---|---|
| Npc Id | Guid | The NPC. |
| Entry Id | Name | The entry's Entry ID in a knowledge asset of the world. |

#### Revoke Knowledge

*Callable* · menu: LineageAI › Knowledge

Takes back a knowledge entry given with Grant Knowledge. The entry's audience rules still apply.

| Input | Type | Description |
|---|---|---|
| Npc Id | Guid |  |
| Entry Id | Name |  |

#### Add Memory

*Callable* · menu: LineageAI › Memory

Records something the NPC experienced, dated today, e.g. "You saw a stranger take the necklace." The NPC finds it when the player asks about it. It can be shareable, private (told only when asked directly) or secret (only its topic, until a world flag reveals it). Saved with the next save.

| Input | Type | Description |
|---|---|---|
| Npc Id | Guid | The NPC. |
| Memory | Lineage Memory Spec | What happened, its visibility, and for secrets the topic and the revealing flag. |

| Output | Type | Description |
|---|---|---|
| Return Value | Guid | The memory's ID, for Remove Memory and the events; invalid if the NPC does not exist or the text is empty. |

#### Remove Memory

*Callable* · menu: LineageAI › Memory

Removes a memory added with Add Memory. Saved with the next save.

| Input | Type | Description |
|---|---|---|
| Npc Id | Guid |  |
| Memory Id | Guid |  |

#### Events

Bind them with **Bind Event to …** (drag from the target and type the event's name), or click **+** next to the event on a component or widget variable.

| Event | Parameters | When it fires |
|---|---|---|
| On Knowledge Surfaced | Npc Id (Guid), Entry Id (Name) | An unlocked knowledge entry was put in front of the NPC this turn (the NPC may tell it). Use it to advance a quest. |
| On Knowledge Deflected | Npc Id (Guid), Entry Id (Name) | A locked knowledge entry came up and the NPC was told only to steer away from its topic. |
| On Memory Shared | Npc Id (Guid), Memory Id (Guid) | A recorded memory was put in front of the NPC (Shareable, Private, or revealed). |
| On Memory Withheld | Npc Id (Guid), Memory Id (Guid) | A Secret memory came up; the NPC learned only its topic and steered away. |

---

## 'And Wait' nodes: generated events

Blueprint nodes that have the language model write an event for a character and continue when it is added: Request Daily Event And Wait, Request Major Life Event And Wait. Use them to tell the player what happened.

#### Request Daily Event And Wait

*Async ('And Wait')* · menu: LineageAI › Memory

Has the language model write an everyday event for the character (a meal, work, a walk) and adds it to their day; it becomes part of the day's memory and the character can talk about it. Continues when the event is added.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character (a LineageAI Character Component's Character ID). |

| Output | Type | Description |
|---|---|---|
| On Success | exec pin: Text (String) | The event was written and added to the character. Text is the event, in the character's own words ("I ..."). |
| On Failure | exec pin: Text (String) | No event was added. Text says why (unknown or dead character, the model is not loaded or wrote nothing). |

#### Request Major Life Event And Wait

*Async ('And Wait')* · menu: LineageAI › Memory

Has the language model write a lasting milestone for the character and adds it to their life events; it may give them a new trait. The character remembers it for the rest of their life. Continues when the event is added.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character (a LineageAI Character Component's Character ID). |

| Output | Type | Description |
|---|---|---|
| On Success | exec pin: Text (String) | The event was written and added to the character. Text is the event, in the character's own words ("I ..."). |
| On Failure | exec pin: Text (String) | No event was added. Text says why (unknown or dead character, the model is not loaded or wrote nothing). |

---

## LineageAI Database Subsystem

The save files: one SQLite file per save in Saved/LineageAI/DB. One per game instance: get it with Get Game Instance Subsystem. Games use it to list and delete saves (Get Save Files, Delete Save File) and to pick the save to load (Active Save Name). The other functions read or write the open save directly and are C++ only; the population subsystem uses them.

**How to get it:** add **Get Game Instance Subsystem** and pick *LineageAI Database Subsystem* as its class (or right-click and type "LineageAI Database Subsystem").

#### Get Character From Database

*Callable* · menu: LineageAI › Advanced

Advanced: one character as stored in the open save file (without changes since the last save). Use the population subsystem's Get Character in games.

| Input | Type | Description |
|---|---|---|
| Character ID | Guid | The character. |

| Output | Type | Description |
|---|---|---|
| Out Character Data | Character Data | The stored data. |
| Return Value | Boolean | True if the save has the character. |

#### Get Random Alive Character IDs

*Callable* · menu: LineageAI › Characters › Queries

Random living characters of the open save, e.g. to pick villagers to spawn.

| Input | Type | Description |
|---|---|---|
| Count | Integer | How many (at most). Default: `20`. |
| Min Age | Integer | Only characters at least this old (e.g. 18 to leave out children); 0 = any age. Default: `0`. |

| Output | Type | Description |
|---|---|---|
| Return Value | Array of Guid | The characters' IDs. |

#### Get Save Files

*Callable* · menu: LineageAI › Saves

The saves in Saved/LineageAI/DB, e.g. for a load menu or to check whether a save exists.

| Output | Type | Description |
|---|---|---|
| Return Value | Array of String | The saves' file names. |

#### Delete Save File

*Callable* · menu: LineageAI › Saves

Deletes a save file for good. An open save is closed first; don't delete the save the game is playing.

| Input | Type | Description |
|---|---|---|
| Filename | String | The save's file name in Saved/LineageAI/DB. |

| Output | Type | Description |
|---|---|---|
| Success | Boolean | True if the file was deleted. |
| Out Message | String | The error when it failed. |

#### Properties

| Property | Type | Description |
|---|---|---|
| Active Save Name | String | The save Load Simulation Async loads when it gets no save name; starting, loading and saving set it to their save. |

---

## LineageAI Character Component

Links an actor (an NPC) to a character of the simulation and holds its conversation with the player. Add it to your NPC Blueprint, set Character ID when spawning (e.g. from Get Random Alive Character IDs), and call Prepare Conversation, Request Chat with Character and Archive and Clear Conversation from your dialogue UI.

**How to get it:** Target: the NPC's *LineageAI Character Component*.

#### Get Character Data

*Pure* · menu: LineageAI › Characters

This character's data from the simulation.

| Output | Type | Description |
|---|---|---|
| Out Data | Character Data | The character's data. |
| Return Value | Boolean | True if the character exists. |

#### Update Character Data

*Callable* · menu: LineageAI › Characters

Writes an edited copy of this character's data back to the simulation and into the save file.

| Input | Type | Description |
|---|---|---|
| In Data | Character Data | The edited data; its ID must be this component's Character ID. |

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean | True if the character was updated. |

Warning: Writes to the save file each time; don't call it every frame.

#### Clear Conversation History

*Callable* · menu: LineageAI › Dialogue

Empties Conversation History without archiving it. To end a conversation, use Archive and Clear Conversation.

#### Get Conversation History

*Pure* · menu: LineageAI › Dialogue

A copy of the open conversation (see Conversation History).

| Output | Type | Description |
|---|---|---|
| Return Value | Array of LLMChat Message | The messages, oldest first. |

#### Archive and Clear Conversation

*Callable* · menu: LineageAI › Dialogue

Call when the conversation ends (the chat closes or the player walks away). Talking to this character again within Archive Grace Seconds continues the same conversation; after that it is summarized and stored in the character's memory. Also stops a Prepare Conversation that is still reading.

#### Request Chat with Character

*Callable* · menu: LineageAI › Dialogue

Sends one line of the player to this character. Bind On Success (the whole reply), On Stream Update (each new piece of the reply; append the pieces for a typing effect) and On Failure on the returned task.

| Input | Type | Description |
|---|---|---|
| In History | Array of LLMChat Message | The conversation so far: Get Conversation History, or an empty array for a new conversation. |
| New User Message | String | What the player says. |
| In Current Time | String | The time as "DD/MM/YYYY HH:MM" (Get Timestamp); empty or another format: the current time is used. |

| Output | Type | Description |
|---|---|---|
| Return Value | Request Dialogue Task (object) | The request; nothing if the character is unknown. |

#### Prepare Conversation

*Callable* · menu: LineageAI › Dialogue

Call when the player starts talking to this character (e.g. on the interact key, as the chat box opens). The model reads the character's persona while the player types, so the first reply comes sooner; on a CPU or a GPU short of VRAM that saves many seconds. If the player closes the chat without talking, call Archive and Clear Conversation as usual: it stops the preparation.

#### Get Current Location Name

*Pure* · menu: LineageAI › Locations

The place the character is at (see Current Location Name). NPCs mention it in conversation.

| Output | Type | Description |
|---|---|---|
| Return Value | String |  |

#### Get Current Destination Name

*Pure* · menu: LineageAI › Locations

The place the character is walking to (see Current Destination Name).

| Output | Type | Description |
|---|---|---|
| Return Value | String |  |

#### Set Current Location Name

*Callable* · menu: LineageAI › Locations

Sets where the character is, if your own movement code moves it instead of the behaviour tree tasks.

| Input | Type | Description |
|---|---|---|
| In Name | String |  |

#### Set Current Destination Name

*Callable* · menu: LineageAI › Locations

Sets where the character is going, if your own movement code moves it.

| Input | Type | Description |
|---|---|---|
| In Name | String |  |

#### Initialize Spawn Location

*Callable* · menu: LineageAI › Locations

Sets Current Location Name from the marker the character spawned at; call it after spawning.

| Input | Type | Description |
|---|---|---|
| Spawn Location | Lineage Location Actor (object) |  |

#### Properties

| Property | Type | Description |
|---|---|---|
| Character ID | Guid | Which character of the simulation this actor is. Set it when spawning the actor (Expose on Spawn). |
| Conversation History | Array of LLMChat Message | The open conversation with the player: system, player ("user") and NPC ("assistant") messages. The plugin keeps it up to date; read it to show the conversation, and pass it to Request Chat with Character. |
| Is in Conversation | Boolean | True while the player talks to this character. Your dialogue UI sets it; Archive and Clear Conversation resets it. Behaviour trees can check it to keep the NPC still. |
| Current Location Name | String | The place the character is at, as the NPC names it ("Market Square"); empty while walking. Set by the behaviour tree tasks and the spawner. |
| Current Destination Name | String | The place the character is walking to; empty when it is not walking anywhere. |

---

## Request Dialogue Task (returned by Request Chat With Character)

One line of the player to an NPC and the NPC's reply. Usually created by the character component's Request Chat with Character.

#### Request Character Chat

*Async ('And Wait')* · menu: LineageAI › Dialogue

Sends one line of the player to an NPC given by its profile. Most games use the character component's Request Chat with Character instead, which also adds the NPC's memories and recall.

| Input | Type | Description |
|---|---|---|
| Profile | Character Profile | The NPC's profile (Get Character Profile). |
| In History | Array of LLMChat Message | Earlier messages, used only when no conversation with this character is open. Pass empty to start a new chat. |
| New User Message | String | What the player says. |
| In Current Time | String | The time as "DD/MM/YYYY HH:MM" (Get Timestamp). |
| In Current Destination Name | String | Where the NPC is walking to, if anywhere. |
| In Current Location Name | String | Where the NPC is. |
| In Turn Context Extra | String | Optional private awareness for this turn only (not spoken), e.g. something the NPC just recalled. |
| In Persona Extra | String | Optional always-on knowledge added to the persona when a conversation starts. |

| Output | Type | Description |
|---|---|---|
| On Success | exec pin: Reply (String) | The NPC finished its reply. Reply is the whole reply, as it is stored in the conversation. |
| On Failure | exec pin: Response Message (LLMChat Message) | No reply: the model is not loaded, the character is unknown, or generation failed. The message's Content says why. |
| On Stream Update | exec pin: Stream Chunk Text (String) | A new piece of the reply while the NPC is still "speaking" (only the new text). Append the pieces for a typing effect. |

#### Events

Bind them with **Bind Event to …** (drag from the target and type the event's name), or click **+** next to the event on a component or widget variable.

| Event | Parameters | When it fires |
|---|---|---|
| On Success | Reply (String) | The NPC finished its reply. Reply is the whole reply, as it is stored in the conversation. |
| On Failure | Response Message (LLMChat Message) | No reply: the model is not loaded, the character is unknown, or generation failed. The message's Content says why. |
| On Stream Update | Stream Chunk Text (String) | A new piece of the reply while the NPC is still "speaking" (only the new text). Append the pieces for a typing effect. |

---

## LineageAI Location Registry

Knows every Lineage Location Actor in the level, so a place of the world data asset ("Market Square", an NPC's home) can be turned into a marker to walk to. Markers spawned or destroyed during play are added and removed automatically.

**How to get it:** add **Get World Subsystem** and pick *LineageAI Location Registry* as its class (or right-click and type "LineageAI Location Registry").

#### Rebuild Index

*Callable* · menu: LineageAI › Locations

Searches the level for location markers again. Only needed if you changed markers' categories or IDs during play.

#### Get Markers by Category

*Pure* · menu: LineageAI › Locations

Every marker of a place, e.g. all "Market Square" markers.

| Input | Type | Description |
|---|---|---|
| Category | Name | The place's display name in the world data asset (the marker's Location Category). |

| Output | Type | Description |
|---|---|---|
| Return Value | Array of Lineage Location Actor (object) | The markers. |

#### Find Marker by ID

*Pure* · menu: LineageAI › Locations

The marker with this Location ID, e.g. a house "House_03".

| Input | Type | Description |
|---|---|---|
| Location ID | String | The marker's Location ID. |

| Output | Type | Description |
|---|---|---|
| Return Value | Lineage Location Actor (object) | The marker, or nothing. |

#### Resolve Location

*Pure* · menu: LineageAI › Locations

The marker an NPC should walk to for a place: one of the place's markers for a public place; for a private place (a home), the marker whose Location ID the NPC has stored (PrivateCustomDataValue), else any marker of the place.

| Input | Type | Description |
|---|---|---|
| Option | Lineage AILocation Option | The place, from the world data asset. |
| Private Custom Data Value | String | For private places: the Location ID of this NPC's own marker (e.g. its home), or empty. |
| Querier | Pawn (object) | The NPC's pawn, for the Nearest strategy. |
| Strategy | Lineage Location Selection Strategy | How to pick among several markers of a public place. |

| Output | Type | Description |
|---|---|---|
| Out Display Name | String | The name of the chosen place, as NPCs say it. |
| Return Value | Lineage Location Actor (object) | The marker, or nothing if the level has none for this place. |

---

## Lineage Location Actor

Marks a place of the world data asset in the level: NPCs walk here and measure directions from it. Place one for each place (several for a large public place); set Category Source to your world data asset and pick the place. Give homes a unique Location ID (e.g. House_03).

**How to get it:** Target: a *Lineage Location Actor* in the level.

#### Get Location Display Name

*Pure* · menu: LineageAI › Locations

The place's name as NPCs say it: the Location Category, or the Location ID when no category is set.

| Output | Type | Description |
|---|---|---|
| Return Value | String |  |

#### Get Location ID

*Pure* · menu: LineageAI › Locations

This marker's Location ID.

| Output | Type | Description |
|---|---|---|
| Return Value | String |  |

#### Get Location Category

*Pure* · menu: LineageAI › Locations

This marker's place (Location Category).

| Output | Type | Description |
|---|---|---|
| Return Value | Name |  |

---

## Blueprint library (no target needed)

Blueprint helpers for LineageAI characters and dates. The "(Data Only)" functions change a character struct in place; to change a character in the simulation, pass the result to Update Character.

#### Create Character

*Callable* · menu: LineageAI › Characters

Makes a new character struct with a new ID. Add it to the simulation with Add Character.

| Input | Type | Description |
|---|---|---|
| Is Alive | Boolean | True for a living character. |
| First Name | Name | The given name. |
| Surname | Name | The family name. |
| Age | Integer | Age in years. |
| Gender | Character Gender | The character's gender. |
| Culture Tag | Name | Optional tag for your own culture rules; the plugin only passes it on to children. |
| Traits | Array of Name | Trait row names from the world's trait table. |

| Output | Type | Description |
|---|---|---|
| Return Value | Character Data | The new character. |

#### Get Character Full Name

*Pure* · menu: LineageAI › Characters

"First Surname", e.g. for name tags and dialogue windows.

| Input | Type | Description |
|---|---|---|
| Character | Character Data | The character. |

| Output | Type | Description |
|---|---|---|
| Return Value | String | The full name; only the first name if the character has no surname. |

#### Get Day Number

*Pure* · menu: LineageAI › Time

A date's day number: days since the calendar's start. The difference of two day numbers is the days between them. Get Day Digest takes it.

| Input | Type | Description |
|---|---|---|
| Date | Lineage Game Date | A date in the world's calendar, e.g. Get Current Date. |

| Output | Type | Description |
|---|---|---|
| Return Value | Integer | The day number. |

#### Get Date From Day Number

*Pure* · menu: LineageAI › Time

The date of a day number (see Get Day Number).

| Input | Type | Description |
|---|---|---|
| Day Number | Integer | A day number. |

| Output | Type | Description |
|---|---|---|
| Return Value | Lineage Game Date | The date in the world's calendar. |

#### Format Date

*Pure* · menu: LineageAI › Time

A date as players read it: "14 March, year 12", with the month names of the world's calendar.

| Input | Type | Description |
|---|---|---|
| Date | Lineage Game Date | A date in the world's calendar. |

| Output | Type | Description |
|---|---|---|
| Return Value | String | The date as text. |

#### Get Population Summary

*Callable* · menu: LineageAI › Characters › Queries

The population statistics as a small table for a UI panel: the living, adults, children, married, women, men and the dead; a row of age groups (one column per decade) with the number of people in each; the most common traits by display name. Numbers use thousands separators. The columns are aligned with spaces, so show it in a monospaced font (e.g. Roboto Mono).

| Input | Type | Description |
|---|---|---|
| Top Traits | Integer | How many of the most common traits to list (0 lists none). Default: `5`. |

| Output | Type | Description |
|---|---|---|
| Return Value | String | Several lines of text, e.g. "Living       10,890". |

Warning: Goes through every living character and asks the save for the dead; call it when the player asks, not every frame.

---

## LineageAI Settings

The plugin's settings: Project Settings > Plugins > LineageAI Settings. The defaults suit most games; tuning options are under Advanced.

**How to get it:** Use **Get LineageAI Settings** for the object.

#### Get LineageAI Settings

*Pure* · menu: LineageAI › Settings

The plugin's Project Settings (Project Settings > Plugins > LineageAI Settings), e.g. to read them in an options menu.

| Output | Type | Description |
|---|---|---|
| Return Value | LineageAI Settings (object) |  |

#### Get Max System Threads

*Pure* · menu: LineageAI › Settings

The number of CPU threads this machine has, e.g. to offer a thread count in an options menu.

| Output | Type | Description |
|---|---|---|
| Return Value | Integer |  |

#### Get Context Size

*Pure* · menu: LineageAI › Settings

The Context Size setting, in tokens.

| Output | Type | Description |
|---|---|---|
| Return Value | Integer |  |

#### Set Context Size

*Callable* · menu: LineageAI › Settings

Changes Context Size (2048 to 131072; other values are clamped). Takes effect at the next Start Backend; Save Settings keeps it for the next start.

| Input | Type | Description |
|---|---|---|
| New Context Size | Integer |  |

#### Get Gpu Layer Count

*Pure* · menu: LineageAI › Settings

The GPU Layer Count setting: -1 = as many as fit, 0 = CPU only, N = that many layers on the GPU.

| Output | Type | Description |
|---|---|---|
| Return Value | Integer |  |

#### Set Gpu Layer Count

*Callable* · menu: LineageAI › Settings

Changes GPU Layer Count, e.g. from a "run AI on CPU" option. Takes effect at the next Start Backend; Save Settings keeps it.

| Input | Type | Description |
|---|---|---|
| New Gpu Layer Count | Integer |  |

#### Get Thread Count

*Pure* · menu: LineageAI › Settings

The Thread Count setting (0 = chosen from the machine's cores).

| Output | Type | Description |
|---|---|---|
| Return Value | Integer |  |

#### Set Thread Count

*Callable* · menu: LineageAI › Settings

Changes Thread Count (0 to 32). Takes effect at the next Start Backend; Save Settings keeps it.

| Input | Type | Description |
|---|---|---|
| New Thread Count | Integer |  |

#### Save Settings

*Callable* · menu: LineageAI › Settings

Keeps Context Size, GPU Layer Count and Thread Count for the next start of a packaged game. They are stored in the player's GameUserSettings.ini (section LineageAI.PlayerSettings), only where they differ from the project's settings. In the editor a change lasts for the editor session; Project Settings > Plugins > LineageAI changes the project's values.

---

## LineageAI Knowledge Condition

When a knowledge entry may be shared. Make your own in Blueprint (parent class LineageAI Knowledge Condition) and override Is Satisfied.

#### Is Satisfied

*Callable* · menu: LineageAI › Knowledge

Return true when the entry may be shared with the player now. Called during conversations; keep it fast.

| Output | Type | Description |
|---|---|---|
| Return Value | Boolean |  |

---

## LineageAI Database Browser

UMG Wrapper for the Slate-based Database Inspector.

**How to get it:** Target: the *LineageAI Database Browser* widget.

#### Set Spawn Button State

*Callable* · menu: LineageAI › UI

Toggles the visual state of the spawn button.

| Input | Type | Description |
|---|---|---|
| Is Spawned | Boolean | True if the character currently exists as an actor in the world. |

#### Force Refresh List

*Callable* · menu: LineageAI › UI

Forces the underlying character list to re-query the database and refresh.

#### Events

Bind them with **Bind Event to …** (drag from the target and type the event's name), or click **+** next to the event on a component or widget variable.

| Event | Parameters | When it fires |
|---|---|---|
| On Character Selected | Character ID (Guid) | Event that fires when a character record is clicked. |
| On Spawn Character Requested | Character ID (Guid) | Event that fires when the 'Spawn' action is triggered for a character. |
| On Database Closed | none | Event that fires when the user clicks the close button in the UI. |

---

## Events (delegates)

All Blueprint events of the plugin in one table. The class column says where to bind them.

| Event | On | Parameters | When it fires |
|---|---|---|---|
| On Backend State Changed | LineageAI LLM Subsystem | Is Ready (Boolean) | Fires when the model finished loading (true) and when it failed or was stopped (false). Get Model Error says why it failed. |
| On Token Generation State Changed | LineageAI LLM Subsystem | Is Generating (Boolean) | Fires when the model starts (true) and stops (false) writing an NPC reply, e.g. to show a "thinking" indicator. |
| On Async Operation Finished | LineageAI Population Subsystem | Job Type (Lineage Job Type), Success (Boolean), Message (String) | Fires when a background operation (new simulation, load, save, time skip) finished, with its type, success and a message. |
| On Character Died | LineageAI Population Subsystem | Character ID (Guid) | A character died during play. Spawned actors of that character should react (e.g. be removed). |
| On Character Born | LineageAI Population Subsystem | Character ID (Guid) | A child was born during play. |
| On Characters Married | LineageAI Population Subsystem | First Character ID (Guid), Second Character ID (Guid) | Two characters married during play. |
| On Knowledge Surfaced | LineageAI Memory Subsystem | Npc Id (Guid), Entry Id (Name) | An unlocked knowledge entry was put in front of the NPC this turn (the NPC may tell it). Use it to advance a quest. |
| On Knowledge Deflected | LineageAI Memory Subsystem | Npc Id (Guid), Entry Id (Name) | A locked knowledge entry came up and the NPC was told only to steer away from its topic. |
| On Memory Shared | LineageAI Memory Subsystem | Npc Id (Guid), Memory Id (Guid) | A recorded memory was put in front of the NPC (Shareable, Private, or revealed). |
| On Memory Withheld | LineageAI Memory Subsystem | Npc Id (Guid), Memory Id (Guid) | A Secret memory came up; the NPC learned only its topic and steered away. |
| On Success | Request Dialogue Task (returned by Request Chat With Character) | Reply (String) | The NPC finished its reply. Reply is the whole reply, as it is stored in the conversation. |
| On Failure | Request Dialogue Task (returned by Request Chat With Character) | Response Message (LLMChat Message) | No reply: the model is not loaded, the character is unknown, or generation failed. The message's Content says why. |
| On Stream Update | Request Dialogue Task (returned by Request Chat With Character) | Stream Chunk Text (String) | A new piece of the reply while the NPC is still "speaking" (only the new text). Append the pieces for a typing effect. |
| On Character Selected | LineageAI Database Browser | Character ID (Guid) | Event that fires when a character record is clicked. |
| On Spawn Character Requested | LineageAI Database Browser | Character ID (Guid) | Event that fires when the 'Spawn' action is triggered for a character. |
| On Database Closed | LineageAI Database Browser | none | Event that fires when the user clicks the close button in the UI. |

---

## Structs

Use **Break *Name*** to read a struct's fields and **Make *Name*** to build one. Fields marked *Advanced* are under the small arrow at the bottom of a Make or Break node.

### Character Data

`FCharacterData`

One character of the simulation: identity, family links, traits, life story, memories of the player and custom data. Get it with Get Character; change a copy and pass it to Update Character.

| Field | Type | Description |
|---|---|---|
| ID | Guid | The globally unique identifier for this character. |
| Spouse ID | Guid | The GUID of this character's current spouse. Invalid if unmarried. |
| Parents | Array of Guid | Array of GUIDs pointing to this character's biological parents. |
| Children | Array of Guid | Array of GUIDs pointing to this character's children. |
| Siblings | Array of Guid | Array of GUIDs pointing to this character's siblings. |
| Traits | Array of Name | Array of internal trait names currently active on this character. |
| Life Event Log | Array of String | Chronological list of major life events generated over the character's lifetime. |
| Daily Event Log | Array of String | Transient log of minor daily occurrences. Wiped at the end of each simulated day. |
| Conversation Summary Log | Array of String | LLM-generated summaries of past direct conversations with the player. |
| Encountered Player | Boolean | True once the player has talked to this character. |
| Known Player Name | String | The name the player told this character; kept even when forgotten (use Get Player Acquaintance to know whether the character still remembers it). |
| Custom Data | Map of String to String | Extra values stored with the character: the plugin's own (Occupation, BirthDate, PlayerFamiliarity, Home, …) and yours (Set Character Custom Data). |
| First Name | Name | The character's given name. |
| Surname | Name | The character's family name. |
| Culture Tag | Name | Optional tag for your own culture rules; children get their mother's. The plugin does not use it otherwise. |
| Age | Integer | Current age in simulated years. |
| Gender | Character Gender | The character's gender; NPCs are told it, and the simulation pairs men and women for marriages and births. |
| Is Alive | Boolean | True if the character is currently alive in the simulation. |
| Is Spawned | Boolean | True while an actor of this character is spawned in the level. Your spawner sets it; Find Characters by Criteria can filter by it. |
| Is Dirty *(Advanced)* | Boolean | Managed by the plugin: changed since the last save. Don't set it yourself. |
| Is New in DB *(Advanced)* | Boolean | Managed by the plugin: not in the save file yet. Don't set it yourself. |

### Character Profile

`FCharacterProfile`

Aggregated snapshot used to provide full context to the LLM.

| Field | Type | Description |
|---|---|---|
| Self | Character Data | The primary character's core data. |
| Spouse | Character Data | The primary character's spouse data. Invalid if unmarried. |
| Parents | Array of Character Data | Array containing data for the character's biological parents. |
| Children | Array of Character Data | Array containing data for all of the character's children. |
| Siblings | Array of Character Data | Array containing data for all of the character's siblings. |
| Late Spouse | Character Data | The spouse who died while married to this character (CustomData "LateSpouseID"). Invalid if none. |
| Yesterday Digest | String | One-line digest of the character's previous game day (events and places); empty if nothing was recorded. |

### Character Query Criteria

`FCharacterQueryCriteria`

Criteria used to filter character searches within the database or population cache.

| Field | Type | Description |
|---|---|---|
| Filter by IDs | Array of Guid | If populated, restricts the search strictly to these specific GUIDs. |
| Filter by Life Status | Boolean | If true, the query will filter results based on the bIsAlive state. |
| Is Alive | Boolean | The required life state to match if bFilterByLifeStatus is true. |
| Filter by Spawned | Boolean | If true, only returns characters that currently have a spawned 3D representation. |
| Name Contains | String | Matches characters whose first name or surname contains this string. Ignored if empty. |
| Filter by Age | Boolean | If true, clamps the search to the MinAge and MaxAge boundaries. |
| Min Age | Integer | Minimum age bound (inclusive). |
| Max Age | Integer | Maximum age bound (inclusive). |
| Filter by Gender | Boolean | If true, restricts the search to a specific gender. |
| Gender to Match | Character Gender | The gender to match if bFilterByGender is true. |
| Required Traits | Array of Name | Characters must possess ALL traits in this array to be included. |
| Excluded Traits | Array of Name | Characters possessing ANY trait in this array will be excluded from results. |

### Character Trait

`FCharacterTrait` · a row type for Data Tables

Core data structure representing a single inheritable or assignable trait for a character.

| Field | Type | Description |
|---|---|---|
| Display Name | Text | The localized string used when presenting this trait in the player UI. |
| Trait Group Name | Name | The ID of the FTraitGroupDefinition this trait belongs to (determines exclusivity). |
| Incompatible Traits | Array of Name | Array of trait IDs that cannot exist on the same character as this trait. |
| Inheritance Weight | Float | The base multiplier for how likely this trait is to be passed down during reproduction. |
| Mutation Chance | Float | The probability that this trait will spontaneously appear on a child without being inherited. |
| Dominance | Trait Dominance | Determines how this trait competes with parental traits when generating offspring. |
| Heritable | Boolean | If false, this trait acts as a purely acquired life event and cannot be passed to children. |
| Persona Directive | Text | One-sentence behavioral directive injected into LLM system prompts to enforce this trait's voice. |

### Fertility Settings

`FFertilitySettings`

When children are born in the simulation: the mothers' ages and the yearly chance.

| Field | Type | Description |
|---|---|---|
| Fertility Start Age | Integer | The youngest age at which a married woman has children. |
| Fertility End Age | Integer | The oldest age at which a married woman has children. |
| Base Yearly Birth Chance | Float | Yearly chance (0–1) that a married woman of fertile age has a child. Lower above the Population Carrying Capacity. |
| Fertility Age Factor Curve | UCurveFloat (soft reference) | Optional: multiplies the birth chance by age (X is the mother's age, Y a factor, usually 0–1). Empty: the same chance at every fertile age. |

### Fertility Settings Override

`FFertilitySettingsOverride`

Fertility settings to change: only fields whose Override box is ticked replace the defaults.

| Field | Type | Description |
|---|---|---|
| Override Fertility Start Age | Boolean | Tick to replace the default fertility start age with the value below. |
| Fertility Start Age | Integer | The youngest age at which a married woman has children. |
| Override Fertility End Age | Boolean | Tick to replace the default fertility end age with the value below. |
| Fertility End Age | Integer | The oldest age at which a married woman has children. |
| Override Base Yearly Birth Chance | Boolean | Tick to replace the default yearly birth chance with the value below. |
| Base Yearly Birth Chance | Float | Yearly chance (0–1) that a married woman of fertile age has a child. |

### LLMChat Message

`FLLMChatMessage`

Represents a single message in a chat conversation conforming to the standard LLM format.

| Field | Type | Description |
|---|---|---|
| Role | String | The author of the message (e.g., "system", "user", "assistant"). |
| Content | String | The actual text content of the message. |
| Context | String | User turns only: situational awareness for this turn (time, place). Rendered before the spoken text, never treated as speech. |

### LLMChat Options

`FLLMChatOptions`

Sampler options for an LLM chat request.

| Field | Type | Description |
|---|---|---|
| Temperature | Float | Sampling temperature. Lower values produce more deterministic output. |
| Top P | Float | Nucleus sampling threshold. Lower values restrict token choice. |
| Repeat Penalty | Float | Repetition penalty. Values slightly above 1.0 discourage repeated tokens without forcing thesaurus speech. |

### LLMChat Request

`FLLMChatRequest`

Payload structure sent to the LLM backend for chat requests.

| Field | Type | Description |
|---|---|---|
| Model | String | The name of the model to target. (Ignored by native LlamaCpp backend.) |
| Messages | Array of LLMChat Message | The array of messages representing the current conversational context. |
| Stream | Boolean | Whether to stream the response back token-by-token. |
| Options | LLMChat Options | Sampler options (temperature, top_p) for this request. |

### Lineage AILocation Option

`FLineageAILocationOption`

A place of the world that NPCs know, talk about and walk to. Mark it in the level with Lineage Location Actors.

| Field | Type | Description |
|---|---|---|
| Display Name | String | The place's name as NPCs say it, e.g. "Market Square". Location actors pick it as their category. |
| Action Tag | String | The goal the Request LLM Goal task writes to the blackboard when an NPC picks this place, e.g. "[GoMarket]" (written without brackets: GoMarket). |
| Description | String | What NPCs know about the place and say when asked: what it is, and directions ("Follow the lane east out of the square and cross the stone bridge."). |
| Is Shared Public Location | Boolean | True: a public place everyone knows (market, tavern). False: a private place (a home); an NPC knows its own through custom data "<Name>ID" (e.g. HomeID = the marker's Location ID). |
| Preferred Start Hour | Integer | First hour this place is normally visited (0 to the calendar's hours per day - 1). -1 = any time. The range may wrap past midnight (e.g. 20 to 7 for Home). |
| Preferred End Hour | Integer | The hour (exclusive) after which visits count as off-hours. -1 = any time. |
| Affinity Occupations | Array of String | Occupations drawn to this place (case-insensitive). Their prior is multiplied by the goal settings' OccupationAffinityFactor. |
| Base Weight | Float | Relative prior weight before time, occupation and recent-visit factors. 0 = never chosen. |
| Arrival Radius *(Advanced)* | Float | NPCs walk to a random reachable point within this distance of the chosen marker (written to the goal task's Target Vector key), so a crowd spreads over the area instead of piling onto one spot. Also counts as "already here" for the goal task. 0 = the marker itself. |

### Lineage Calendar

`FLineageCalendar`

The world's calendar: hour and day lengths and the months of the year. There are no leap years. The defaults are 60-minute hours, 24-hour days and the 12 Gregorian months (365 days); a world only changes them for a calendar of its own. One calendar is active at a time, set when a world data asset is bound. Change it only before a new game: saved day numbers depend on it.

| Field | Type | Description |
|---|---|---|
| Minutes Per Hour | Integer | Minutes in one hour of this world; Advance Clock counts in these minutes. |
| Hours Per Day | Integer | Hours in one day. Morning, afternoon, evening and night are spread over the day in the same shares as on a 24-hour day. |
| Months | Array of Lineage Calendar Month | The months of the year in order, each with its name and length. Empty: the 12 Gregorian months. |

### Lineage Calendar Month

`FLineageCalendarMonth`

| Field | Type | Description |
|---|---|---|
| Name | String | What NPCs call the month ("14 March"). |
| Days | Integer | How many days the month has. |

### Lineage Choice Option

`FLineageChoiceOption`

One option the model can choose (e.g. a place an NPC could go to).

| Field | Type | Description |
|---|---|---|
| Label | String | The option's short name. |
| Description | String | What the option means, for the model. |
| Prior Weight | Float | Relative data-driven preference; blended with the model's judgement. |

### Lineage Choice Result

`FLineageChoiceResult`

Which option the model chose and how sure it was.

| Field | Type | Description |
|---|---|---|
| Request Id | Integer | The request this answers. |
| Chosen Index | Integer | The chosen option's index; -1 if none. |
| LLMProbabilities | Array of Float | The model's distribution over options (empty when the prior alone decided). |
| Final Probabilities | Array of Float | The odds the choice was drawn from: the model's judgement blended with the prior. |
| Used LLM | Boolean | False when the prior alone decided (model off, not loaded, or asked too recently). |
| Label Mass | Float | Share of the model's full next-token probability that landed on option letters; low values mean the prompt is not being followed. |

### Lineage Conversation Digest

`FLineageConversationDigest`

Structured notes about a conversation, kept as the NPC's memory: each item is a short second-person sentence ("They are a cartographer.", "You told them the road is closed.").

| Field | Type | Description |
|---|---|---|
| Player Name | String | The name the player gave for themselves, verified against the transcript; empty if none. |
| Player Facts | Array of String | What the player said about themselves ("They are a cartographer."). |
| Topics | Array of String | What was talked about. |
| Npc Statements | Array of String | What the NPC told or promised the player ("You told them the road is closed."). |
| Open Threads | Array of String | Questions or plans left open. |
| Summary | String | The conversation in one or two sentences. |

### Lineage Game Date

`FLineageGameDate`

A date in the active calendar (FLineageCalendar::Active()); 12 months and 365 days by default, no leap years. Years before the simulation's first year are valid (founders are born before it).

| Field | Type | Description |
|---|---|---|
| Day | Integer | Day of the month, from 1. |
| Month | Integer | Month of the year, from 1. |
| Year | Integer | The year; a new simulation starts in year 1 and its history moves it on. |

### Lineage Goal Selection Settings

`FLineageGoalSelectionSettings`

How NPCs pick their next destination (the Request LLM Goal task): the model judges the places for this character, blended with a prior from your data (preferred hours, occupations, recent visits). The prior alone decides when the model is off, not loaded, or was asked too recently for this NPC.

| Field | Type | Description |
|---|---|---|
| Use LLM | Boolean | Off: NPCs choose by the prior alone (hours, occupations, recent visits), without the model. Saves model time on weak machines. |
| Shared Instructions *(Advanced)* | String | Identical for every NPC so it stays in the KV cache between decisions. {WorldContext} is replaced with the world description. |
| Temperature | Float | 1 = pick in proportion to the blended odds. Lower = the most likely option wins more often; 0 = always the most likely option. |
| Prior Strength *(Advanced)* | Float | Weight of the prior (hours, occupation affinity, recent visits) against the model's judgement. 0 = ignore the prior; 0.5 = a gentle nudge. |
| LLMInfluence *(Advanced)* | Float | How much of the model's judgement of the character is used; the rest is spread evenly over the options as pure chance. 1 = the character sheet decides. Below 1, every decision carries that chance of an out-of-character pick, and NPCs that stay put are re-asked every few seconds, so even 0.9 sends sleeping NPCs out at night. Lower it only if NPCs with similar sheets move as one. |
| Min Seconds Between LLMDecisions *(Advanced)* | Float | Per NPC: decisions made sooner than this after an LLM-backed one use the prior alone. |
| Min Seconds Between Decisions *(Advanced)* | Float | Per NPC: minimum time between any two decisions, so a behaviour tree that fails straight back into the task cannot spin. |
| Initial Decision Jitter Seconds *(Advanced)* | Float | Random delay before an NPC's first decision, so a freshly spawned crowd does not queue all at once. |
| Stay Option Label | String | How the "stay where you are" option is named to the model. |
| Stay Option Description | String | How the "stay" option is described to the model. |
| Stay Prior Weight | Float | The prior weight of staying, compared with the places' Base Weight. |
| Idle Seconds | Float Interval | How long a Stay lasts, picked uniformly from this range. |
| Off Hours Factor | Float | Prior multiplier for a place outside its preferred hours. |
| Occupation Affinity Factor | Float | Prior multiplier when the NPC's occupation is one of the place's Affinity Occupations. |
| Recent Visit Penalty | Float | Prior multiplier for the places the NPC recently came from (see Recent Places Penalized). |
| Recent Places Penalized *(Advanced)* | Integer | How many of the places the NPC came from (not counting where it is now) get RecentVisitPenalty. 1 = only the previous place, which stops A -> B -> A trips. Counted in visits, so it does not depend on the game clock speed. |
| Min Travel Distance *(Advanced)* | Float | A destination closer than this counts as already reached and is treated as Stay. |

### Lineage Knowledge Audience

`FLineageKnowledgeAudience`

Who knows an entry. Characters are generated, so audiences are rules, not IDs. With bEveryone off and both lists empty, only runtime grants qualify.

| Field | Type | Description |
|---|---|---|
| Everyone | Boolean | Every NPC of the world knows the entry. |
| Occupations | Array of String | Any one of these occupations qualifies (case-insensitive). |
| Required Traits | Array of Name | All of these traits are required. |
| Also Runtime Grants | Boolean | NPCs given the entry during play with Grant Knowledge also know it. |

### Lineage Knowledge Context

`FLineageKnowledgeContext`

What unlock conditions can look at; your own Blueprint conditions get it in Is Satisfied.

| Field | Type | Description |
|---|---|---|
| Npc Id | Guid | The NPC the player is talking to. |
| Npc Custom Data | Map of String to String | The NPC's custom data (see Set Character Custom Data). |
| World Flags | Gameplay Tag Container | The world flags that are set. |
| Known Player Name | String | Empty while the NPC does not know the player's name. |
| Past Conversation Count | Integer | Finished conversations with the player, including archived ones. |

### Lineage Knowledge Entry

`FLineageKnowledgeEntry`

One piece of knowledge an NPC may share, gated by audience and unlock conditions.

| Field | Type | Description |
|---|---|---|
| Entry Id | Name | Unique across all knowledge assets of a world; used by GrantKnowledge and the events. |
| Fact | Text | Exactly what the NPC may say once unlocked. |
| Topic Label | String | The only text a deflection reveals, e.g. "the old mine". |
| Search Hints | Array of String | Other ways people might refer to the topic ("the cave-in", "the shaft"). They help the search find the entry by meaning; exact wording does not matter. |
| Audience | Lineage Knowledge Audience | Which NPCs know the entry: everyone, certain occupations or traits, or only those given it with Grant Knowledge. |
| Unlock Conditions | Array of LineageAI Knowledge Condition (object) | All must be satisfied; empty means unlocked. |
| Locked Behavior | Lineage Locked Behavior | What the NPC does while the entry is locked: act as if it knew nothing (Hide), or steer away from the topic (Deflect). |
| Deflection Hint | Text | Optional guidance appended to the deflection note, e.g. "Say it is bad luck to talk about it." |
| Always in Context | Boolean | Put in the persona for the whole conversation (when unlocked) instead of only when it comes up. |
| Priority | Integer | Higher wins when more entries match than fit. |

### Lineage LLMSampler Settings

`FLineageLLMSamplerSettings`

How freely the model writes in this world: dialogue (Chat) and memory notes (Summarizer). The defaults suit Gemma 4.

| Field | Type | Description |
|---|---|---|
| Chat Temperature | Float | Variety of NPC replies: lower is steadier and more predictable, higher more varied and more likely to stray. |
| Chat Top P | Float | Only the most likely words that together reach this probability are considered. Lower is more focused. |
| Chat Repeat Penalty *(Advanced)* | Float | Above 1 discourages repeating the same words; too high makes speech odd. |
| Chat Top K *(Advanced)* | Integer | Candidates kept before top-p. Applied first, so it also bounds per-token sampling cost on large vocabularies. |
| Summarizer Temperature *(Advanced)* | Float | Variety of memory notes and summaries; low keeps them factual. |
| Summarizer Top P *(Advanced)* | Float | Top-p for memory notes and summaries. |
| Summarizer Top K *(Advanced)* | Integer | Top-k for memory notes and summaries. |

### Lineage Memory Record

`FLineageMemoryRecord`

One row of the MemoryArchive table: a day digest, or a conversation summary or life event that overflowed its in-character cap.

| Field | Type | Description |
|---|---|---|
| Record Id | Integer64 | Row ID in MemoryArchive; 0 for records not read from the database. |
| Character ID | Guid | The character the memory belongs to. |
| Kind | Lineage Memory Kind | What kind of memory it is. |
| Game Day | Integer | FLineageGameDate::ToDayNumber() of the day the record describes. |
| Text | String | The memory's text. |

### Lineage Memory Spec

`FLineageMemorySpec`

A memory the game records for one NPC, e.g. something it did in a quest.

| Field | Type | Description |
|---|---|---|
| Text | String | What happened, from the NPC's point of view ("You took the silver necklace from the jeweler's stall."). |
| Visibility | Lineage Memory Visibility | How much the NPC may tell: Shareable, Private (only when pressed) or Secret (only the topic). |
| Topic Label | String | The only text a Secret memory reveals, e.g. "the missing necklace". |
| Deflection Hint | Text | Optional guidance for Private and Secret memories, e.g. "Deny any involvement." |
| Reveal Flag | Gameplay Tag | Once this world flag is set, the memory counts as Shareable. |

### Lineage Name Row

`FLineageNameRow` · a row type for Data Tables

DataTable row structure used to store a pool of names for character generation.

| Field | Type | Description |
|---|---|---|
| Name | Name | The actual string name to be assigned to a character. |

### Lineage Player Acquaintance

`FLineagePlayerAcquaintance`

What an NPC remembers of the player on a given day, from its conversation log and its familiarity with the player. Familiarity (CustomData "PlayerFamiliarity") grows with every conversation: under 5 exchanges 0.5, 5 to 9 exchanges 1, 10 to 19 2, 20 or more 3; a conversation on the same day as the one before counts half. - Below 3 (a few chats): remembered clearly for a month, faintly (no name, no details) for six months, then forgotten. - 3 to below 6 (three real conversations on different days, or one long talk): remembered clearly for a year, faintly (name and the last conversation) for five years, then forgotten. - 6 or more: never forgotten. A conversation after the NPC has forgotten the player starts the familiarity over.

| Field | Type | Description |
|---|---|---|
| Level | Lineage Player Acquaintance | How well the NPC remembers the player today: Stranger, Faint, Clear or Close. |
| Familiarity | Float | Grows with every conversation (0.5 for a short chat up to 3 for a long talk). From 3 the NPC remembers longer; from 6 it never forgets. |
| Days Since Last Talk | Integer | Game days since the last conversation; -1 when unknown. |
| Forgotten | Boolean | They had met, but too long ago: the NPC sees a stranger. |
| Remembers Name | Boolean | The NPC knows the player's name and still remembers it. |
| Known Player Name | String | The player's name as the NPC remembers it; empty when the NPC never learned it or has forgotten it. |

### Lineage Simulation Settings

`FLineageSimulationSettings`

How a world's population is generated and lives: name and trait tables, deaths, births, marriages, traits, size, and what NPCs know of their world. Each world data asset holds its defaults (Simulation Defaults); a save stores the settings it was made with.

| Field | Type | Description |
|---|---|---|
| Master Traits Data Table | UDataTable (soft reference) | The traits characters can have: a table of Character Trait rows (display name, persona directive, inheritance). |
| Male Names Data Table | UDataTable (soft reference) | First names for men and boys: a table of Lineage Name Row rows. |
| Female Names Data Table | UDataTable (soft reference) | First names for women and girls: a table of Lineage Name Row rows. |
| Surnames Data Table | UDataTable (soft reference) | Family names of the founder families: a table of Lineage Name Row rows. |
| Trait Groups Data Table | UDataTable (soft reference) | The rules of the trait groups (exactly one, at most one, up to N): a table of Trait Group Definition rows. |
| Mortality | Mortality Settings | When people die: babies, accidents and old age. |
| Fertility | Fertility Settings | When children are born: the mothers' ages and the yearly chance. |
| Yearly Marriage Chance | Float | Yearly chance (0–1) that an unmarried adult man marries a woman of a suitable age who is not close family. |
| Max Marriage Age Difference | Integer | The largest age gap between spouses, in years. |
| Min Starting Traits | Integer | The fewest traits a founder gets. Children inherit traits instead. |
| Max Starting Traits | Integer | The most traits a founder gets. |
| Population Carrying Capacity | Integer | Soft population limit: above it each married woman's yearly birth chance is divided by population / capacity. The village grows until births and deaths balance, which can be well above this number; deaths are not raised. |
| World Seed *(Advanced)* | Integer | Seed of the world's randomness: the same seed and settings generate the same village and play out the same days. 0 = a new random seed for every new game. The seed in use is stored in the save. |
| World Context Description | String | The world every NPC lives in, in a few sentences: place, era, way of life ("A fishing village on a rocky coast in ancient Greece…"). Every NPC is told this. |
| Negative Constraints | String | What must never appear in what NPCs say or write, e.g. "Nothing modern: no guns, engines, phones or electricity." |

### Lineage Simulation Settings Override

`FLineageSimulationSettingsOverride`

Simulation settings to change, for a new simulation (Start New Simulation (Overrides)) or during play (Apply Simulation Modifier). Only fields whose Override box is ticked replace the world data asset's defaults. The data tables and the world seed can't be overridden.

| Field | Type | Description |
|---|---|---|
| Mortality | Mortality Settings Override | Mortality settings to change. |
| Fertility | Fertility Settings Override | Fertility settings to change. |
| Override Yearly Marriage Chance | Boolean | Tick to replace the default yearly marriage chance with the value below. |
| Yearly Marriage Chance | Float | Yearly chance (0–1) that an unmarried adult man marries. |
| Override Max Marriage Age Difference | Boolean | Tick to replace the default largest age gap between spouses with the value below. |
| Max Marriage Age Difference | Integer | The largest age gap between spouses, in years. |
| Override Min Starting Traits | Boolean | Tick to replace the default fewest starting traits with the value below. |
| Min Starting Traits | Integer | The fewest traits a founder gets. |
| Override Max Starting Traits | Boolean | Tick to replace the default most starting traits with the value below. |
| Max Starting Traits | Integer | The most traits a founder gets. |
| Override Population Carrying Capacity | Boolean | Tick to replace the default population carrying capacity with the value below. |
| Population Carrying Capacity | Integer | Soft population limit: births slow down above it, the population can stay above it (see FLineageSimulationSettings). |
| Override World Context Description | Boolean | Tick to replace the default world description with the value below. |
| World Context Description | String | The world every NPC lives in, in a few sentences. Every NPC is told this. |
| Override Negative Constraints | Boolean | Tick to replace the default negative constraints with the value below. |
| Negative Constraints | String | What must never appear in what NPCs say or write. |

### Mortality Settings

`FMortalitySettings`

When people die in the simulation: babies, accidents, and old age (a curve or a built-in decline).

| Field | Type | Description |
|---|---|---|
| Infant Mortality Rate | Float | Chance (0–1) that a baby dies in its first year. |
| Annual Accident Death Rate | Float | Yearly chance (0–1) of a fatal accident, for everyone over 15. Added to the curve's chance. |
| Mortality Curve | UCurveFloat (soft reference) | Yearly chance (0–1) to die of age: X is the age, Y the chance. Empty: a built-in decline from Age Of Decline Start. |
| Age Of Decline Start | Integer | Without a mortality curve: the age from which the yearly chance to die rises (it reaches certainty 50 years later). Ignored with a curve. |

### Mortality Settings Override

`FMortalitySettingsOverride`

Mortality settings to change: only fields whose Override box is ticked replace the defaults.

| Field | Type | Description |
|---|---|---|
| Override Infant Mortality Rate | Boolean | Tick to replace the default infant mortality with the value below. |
| Infant Mortality Rate | Float | Chance (0–1) that a baby dies in its first year. |
| Override Annual Accident Death Rate | Boolean | Tick to replace the default accident death rate with the value below. |
| Annual Accident Death Rate | Float | Yearly chance (0–1) of a fatal accident, for everyone over 15. |
| Override Age Of Decline Start | Boolean | Tick to replace the default age of decline start with the value below. |
| Age Of Decline Start | Integer | Without a mortality curve: the age from which the yearly chance to die rises. |

### Paged Character Result

`FPagedCharacterResult`

Container for paginated database results.

| Field | Type | Description |
|---|---|---|
| Characters | Array of Character Data | The subset of characters retrieved for the current page. |
| Total Count | Integer | The total number of records matching the query across all pages. |

### Pagination Query

`FPaginationQuery`

Helper struct for paginating large database queries.

| Field | Type | Description |
|---|---|---|
| Page Number | Integer | The 1-based index of the requested page. |
| Items Per Page | Integer | The maximum number of records to return per page. |

### Population Stats

`FPopulationStats`

Numerical breakdown of the current population state.

| Field | Type | Description |
|---|---|---|
| Living Population | Integer | Total number of living entities currently simulated. |
| Deceased Population | Integer | Total number of deceased entities stored in the database. |
| Num Adults | Integer | Total living characters aged 18 and older. |
| Num Children | Integer | Total living characters under the age of 18. |
| Num Married | Integer | Total living characters currently possessing a valid SpouseID. |
| Num Male | Integer | Total living characters identified as Male. |
| Num Female | Integer | Total living characters identified as Female. |
| Num Diverse | Integer | Total living characters identified as Diverse. |
| Age Demographics | Map of Integer to Integer | Maps an age decade (e.g., 20 for 20-29) to the total count of living characters in that bracket. |
| Trait Distribution | Map of Name to Integer | Maps a trait ID to the total count of living characters possessing it. |

### Trait Group Definition

`FTraitGroupDefinition` · a row type for Data Tables

DataTable row defining rules for a category of traits.

| Field | Type | Description |
|---|---|---|
| Selection Rule | Trait Group Rule | How many traits of this group a character can have: at most one, exactly one, up to N, or any number. |
| Max Traits Allowed | Integer | With Max Limited: the most traits of this group one character can have. |
| Description | Text | A note for designers; not used by the simulation. |
| Include in Goal Selection | Boolean | Off: the group's traits don't influence where NPCs go (e.g. appearance groups such as eye colour). |

---

## Enums

### Character Gender

`ECharacterGender`

A character's gender. The simulation pairs men and women for marriages and births; Diverse characters take part in everything else.

| Value | Meaning |
|---|---|
| Male | A man or boy. |
| Female | A woman or girl. |
| Diverse | Neither; the simulation does not marry them (scripted Marry Characters works). |

### Lineage Compare Op

`ELineageCompareOp`

How a Custom Data condition compares the value.

| Value | Meaning |
|---|---|
| Equal | The values are the same. |
| NotEqual | The values differ. |
| Greater | The character's value is greater. |
| GreaterOrEqual | The character's value is greater or the same. |
| Less | The character's value is smaller. |
| LessOrEqual | The character's value is smaller or the same. |

### Lineage Digest Mode

`ELineageDigestMode`

Which kind of conversation notes to write.

| Value | Meaning |
|---|---|
| Rolling | Mid-conversation: folds the oldest exchanges into the running notes. |
| Archive | End of conversation: produces the long-term memory entry. |

### Lineage Flash Attention Policy

`ELineageFlashAttentionPolicy`

Whether the model uses flash attention.

| Value | Meaning |
|---|---|
| Backend Default | On with CUDA; off with Vulkan (some AMD drivers return empty replies with it) and on the CPU. |
| Force On | Always on. |
| Force Off | Always off. |

### Lineage Gpu Backend

`ELineageGpuBackend`

GPU backend used by the llama.cpp runtime. At most one GPU backend is ever registered.

| Value | Meaning |
|---|---|
| Auto | CUDA on NVIDIA cards, else Vulkan on a dedicated GPU, else the CPU. |
| CUDA | NVIDIA cards only. |
| Vulkan | Any GPU with a Vulkan driver (NVIDIA, AMD, Intel), integrated ones included. |
| CPU Only | No GPU: slow with large models; set a Light Chat Model. |

### Lineage Job Type

`ELineageJobType`

Which background operation finished (On Async Operation Finished).

| Value | Meaning |
|---|---|
| Save | Save Simulation Async. |
| Load | Load Simulation Async. |
| Simulation | Simulated years: Advance Time Async, or the history of a new simulation. |
| Generation | A new simulation without history (Simulation Years 0), or a new simulation that failed to start. |

### Lineage Kv Cache Type

`ELineageKvCacheType`

Precision of the model's context memory (KV cache).

| Value | Meaning |
|---|---|
| F16 | Full precision. |
| Q8_0 | Roughly halves the context memory. Only applied while flash attention is active. |

### Lineage Location Selection Strategy

`ELineageLocationSelectionStrategy`

How an NPC picks one marker when a public place (e.g. a market) has several in the level.

| Value | Meaning |
|---|---|
| Random | Any of the markers. |
| Nearest | The marker closest to the NPC. |
| Least Occupied | The marker with the fewest pawns within 6 m; ties at random. |

### Lineage Locked Behavior

`ELineageLockedBehavior`

What an NPC does with an entry it knows but may not share yet. Locked text never enters the prompt either way.

| Value | Meaning |
|---|---|
| Hide | The NPC acts as if it knew nothing. |
| Deflect | The NPC learns only that it knows something about the topic and steers away from it. |

### Lineage Memory Kind

`ELineageMemoryKind`

The kind of an archived memory.

| Value | Meaning |
|---|---|
| DayDigest | What happened on one day: events and places. |
| ConversationSummary | A conversation with the player. |
| LifeEvent | A lasting event of the character's life. |

### Lineage Memory Visibility

`ELineageMemoryVisibility`

How much of a recorded memory the NPC may reveal.

| Value | Meaning |
|---|---|
| Shareable | The NPC shares it when it comes up. |
| Private | The NPC knows the details but keeps them to itself and may lie. A determined player can get it out. |
| Secret | Only the topic label reaches the model; the NPC steers away. Cannot leak. Set a Reveal Flag to share it later. |

### Lineage Model Placement

`ELineageModelPlacement`

Where the dialogue model runs. GpuLayerCount -1 puts as much on the GPU as fits, so a GPU short of VRAM gives Hybrid.

| Value | Meaning |
|---|---|
| NotLoaded | No model is loaded (Start Backend not called yet, still loading, failed or stopped). |
| Gpu | Every layer on the GPU: full speed. |
| Hybrid | Split between GPU and CPU: replies are written at CPU speed for the CPU's share of the layers; NPCs choose destinations without the model. |
| Cpu | CPU only: slow; NPCs choose destinations without the model and recall decides without it. |

### Lineage Model State

`ELineageModelState`

Whether the dialogue model can answer. Get Model State and Get Model Error (LLM subsystem) report it at any time; On Backend State Changed reports each change.

| Value | Meaning |
|---|---|
| Stopped | Start Backend has not been called yet, or Stop Backend was called. |
| Loading | Start Backend was called and the model is loading: a few seconds, up to a minute on the first start after installing. |
| Ready | The model is loaded and NPCs can talk. |
| Failed | The model could not be loaded. Get Model Error says why. |

### Lineage Request Priority

`ELineageRequestPriority`

Priority levels for AI requests to manage background queue ordering vs real-time player chat.

| Value | Meaning |
|---|---|
| High_Chat | Highest priority. Used for direct player-to-NPC conversations. |
| Medium_Summary | Medium priority. Used for background memory condensation and summarization. |
| Low_Goal | Lowest priority. Used for asynchronous NPC goal and life-event generation. |

### Lineage Trait Query Logic

`ELineageTraitQueryLogic`

Whether a trait query needs all of the traits or any one of them.

| Value | Meaning |
|---|---|
| MatchAll | Every trait is needed. |
| MatchAny | One of the traits is enough. |

### Trait Dominance

`ETraitDominance`

Defines the genetic inheritance dominance of a trait.

| Value | Meaning |
|---|---|
| Dominant | Inherited if only one parent has it (Chance > 0). |
| Recessive | Inherited only if BOTH parents have it. |
| Codominant | Can coexist with other traits (e.g., Blood Type AB). |

### Trait Group Rule

`ETraitGroupRule`

Defines the exclusivity and limits of traits within a specific group.

| Value | Meaning |
|---|---|
| OptionalExclusive | 0 or 1 trait allowed (e.g., Hair Color). |
| MandatoryExclusive | Exactly 1 trait MUST be selected (e.g., Skin Tone). |
| MaxLimited | Up to N traits allowed (e.g., Personality flaws). |
| Any | No restriction within this group. |

---

## Settings

**Project Settings → Plugins → LineageAI Settings.** Stored in `Config/DefaultGame.ini`. Settings marked *Advanced* are under the **Advanced** arrow of their section. The *Default* column is the value of a new project.

### Model

| Setting | Default | Description |
|---|---|---|
| Chat Model | – | The chat model: a Gemma 4 model as GGUF, e.g. gemma-4-12b-it-IQ4_XS.gguf. A file name is looked up in Saved/LineageAI/Models; a full path is used as is. |
| Light Chat Model | – | Optional smaller Gemma 4 chat model for weaker machines, e.g. gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf. It is loaded instead of the Chat Model when the Chat Model would not fit entirely in free VRAM, on an integrated GPU, or when the model runs on the CPU only (GPU Layer Count 0, or no usable GPU). Empty = always the Chat Model. An explicit GPU Layer Count above 0 always loads the Chat Model. |
| Embedding Model | embeddinggemma-300M-Q8_0.gguf | EmbeddingGemma 300M (GGUF), e.g. embeddinggemma-300M-Q8_0.gguf, in Saved/LineageAI/Models. Runs on the CPU and lets NPCs find memories by meaning. Empty = memories are found by words only. |
| Context Size | 8192 | Total KV context in tokens, shared by all sequences. 8192 suits Gemma 4; lower it only to save VRAM. |
| Gpu Layer Count | -1 | -1 = fit as many layers as free VRAM allows, 0 = CPU only, N = that many layers on the GPU. |
| Vram Safety Margin MB | 1536 | VRAM left free for the game when GpuLayerCount is -1. The game's textures and effects keep growing after the model loads; raise it for games with heavy graphics. |
| Gpu Backend *(Advanced)* | Auto | Which GPU library runs the model. Auto tries CUDA (NVIDIA), then Vulkan (a dedicated GPU), then the CPU. Set Vulkan if CUDA fails on a machine. Auto skips an integrated GPU (it is usually slower than the CPU); Vulkan uses one, with the Light Chat Model. |
| Thread Count *(Advanced)* | 0 | CPU threads for the model. 0 = chosen from the machine's cores. |
| Flash Attention *(Advanced)* | Backend Default | Flash attention makes long prompts faster and smaller. Backend Default: on with CUDA, off with Vulkan (some drivers fail with it) and the CPU. |
| Kv Cache Type *(Advanced)* | F16 | Precision of the model's context memory. Q8_0 roughly halves it (more VRAM for the game) and needs flash attention. |

### Dialogue

| Setting | Default | Description |
|---|---|---|
| Max Dialogue Tokens | 160 | Hard cap on tokens per NPC reply. |
| Dialogue Soft Token Limit *(Advanced)* | 90 | After this many tokens, an NPC reply ends at the next sentence boundary. 0 disables. |
| Banned Dialogue Characters *(Advanced)* | *()[]{}<>#~\|_ | Any vocabulary token containing one of these characters can never appear in an NPC reply (blocks *actions*, (sighs), [tags], markup). |
| Allow Newlines in Dialogue *(Advanced)* | false | Off: NPC replies are one paragraph (line breaks are blocked), which suits subtitles and speech bubbles. |

### Conversation

| Setting | Default | Description |
|---|---|---|
| Archive Grace Seconds | 45.0 | After a conversation ends, talking to the same NPC within this time continues it instead of starting over. 0 = archive at once. |
| Max Past Conversations in Prompt | 3 | How many earlier conversations with the player an NPC sees in its prompt. |
| Player Memory Duration Scale *(Advanced)* | 1.0 | How long NPCs remember the player, as a multiple of the built-in times. A few chats: a month clearly, six months faintly. Three real conversations or one long talk (familiarity 3 to 6): a year clearly, five years faintly. More: never forgotten. 0 = NPCs never forget the player. |
| Compression Trigger Ratio *(Advanced)* | 0.45 | Background compression starts once the last turn (prompt + reply) used more than this share of the context window. |
| Compression Target Ratio *(Advanced)* | 0.25 | Compression folds the oldest exchanges into notes until the rest fits in this share of the context window. |
| Min Live Pairs *(Advanced)* | 4 | Exchanges (player line + reply) always kept word for word, however long they are. |

### Memory

| Setting | Default | Description |
|---|---|---|
| Max Life Events *(Advanced)* | 50 | Life events kept on a character; older ones move to the memory archive, where recall still finds them. |
| Max Summaries *(Advanced)* | 10 | Conversation summaries kept on a character; older ones move to the memory archive. |
| Max Daily Events *(Advanced)* | 5 | Events kept in a character's log for the current day; the day's log becomes a day digest at midnight. |
| Max Recent Day Digests *(Advanced)* | 7 | Day digests per character kept in memory for prompts; older ones are read from the database. |
| Memory Archive Retention Days *(Advanced)* | 60 | Day digests older than this (in game days) are deleted from the archive when a simulation is loaded. |
| Max Recall Note Chars *(Advanced)* | 480 | Upper bound for everything an NPC recalls in one turn. |
| Max Persona Knowledge Chars *(Advanced)* | 400 | Upper bound for always-in-context knowledge in the persona. |
