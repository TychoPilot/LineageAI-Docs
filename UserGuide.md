# LineageAI User Guide

This guide covers LineageAI 1.0 for Unreal Engine 5.8 on Windows. It walks through setting up the plugin, then the example that comes with it, and then explains each system:
- the world data asset;
- the simulation;
- conversations;
- memories and secrets;
- places;
- the calendar;
- the daily life of the NPCs.

The last sections list the Blueprint API, what to know when you ship a game, and common problems.

All functions named here are Blueprint nodes; in the node menu they are under **LineageAI**. Find the subsystems with **Get World Subsystem** (Population, Memory, Location Registry) and **Get Game Instance Subsystem** (LLM, Database). Every node, setting and field has a tooltip.

**The other documents:**

| Document | What it is for |
|---|---|
| [Tutorial](Tutorial.md) | Builds a living village in your own project, step by step: world data asset, level, NPC, behaviour tree, game mode, spawning, chat window, saving, with a picture of every Blueprint. Do it once the example runs (§1 and §2, or the readme's Quick start). |
| [API Reference](ApiReference.md) | Every Blueprint node with its inputs and outputs, every event, struct, enum and setting. |
| [Example Reference](ExampleReference.md) | Every Blueprint, function, variable and comment of the example content. |

---

## 1. Installation

These steps get the example running. You need a project: any Blueprint or C++ project works (the Tutorial uses **Create project → Games → Third Person → Blueprint**).

1. **Install the plugin.**
   - **From Fab:** in the Epic Games Launcher, open your Fab library, click **Install Plugin** next to LineageAI, choose your UE 5.8 project and click **Install**. The launcher copies the plugin into the project's `Plugins` folder, under a generated folder name such as `LineageA2be5cb9924a1V1`, and it is enabled there.
   - **By hand:** copy the `LineageAI` folder into `<Project>/Plugins/`.

   Then open the project, or restart the editor if it was open. If it worked, **Edit → Plugins** shows LineageAI ticked and **Project Settings** lists **Plugins → LineageAI Settings**.
2. **Download the models** (GGUF files). They are not included in the plugin. On each download page, open **Files and versions** and click the download arrow next to exactly the file name below. Don't use the page's *Use this model* button: it suggests other files.

   | Model | What for | File | Size | Download page | Licence |
   |---|---|---|---|---|---|
   | Gemma 4 12B instruct | NPC dialogue | `gemma-4-12b-it-IQ4_XS.gguf` | 6.4 GB (6,375,734,080 bytes) | [unsloth/gemma-4-12b-it-GGUF](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF) | Apache 2.0 |
   | Gemma 4 E4B instruct QAT (optional) | Light model for weaker machines | `gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf` | 4.2 GB | [unsloth/gemma-4-E4B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-E4B-it-qat-GGUF) | Apache 2.0 |
   | EmbeddingGemma 300M | Finding memories by meaning | `embeddinggemma-300M-Q8_0.gguf` | 334 MB | [ggml-org/embeddinggemma-300M-GGUF](https://huggingface.co/ggml-org/embeddinggemma-300M-GGUF) | [Gemma Terms of Use](https://ai.google.dev/gemma/terms) |

   - **Chat model:** the plugin is tested with the 12B IQ4_XS file. It uses about 7 GB of VRAM with an 8192-token context; with the 1.5 GB the plugin leaves free for your game (*VRAM Safety Margin*), it needs about 8 GB free to run entirely on the GPU.
     - **In the editor of a new project:** a new UE 5.8 project (DirectX 12, Lumen, virtual shadow maps) takes about 6 GB of VRAM for the editor itself. On a 12 GB card the 12B then runs partly on the CPU. Measured on an RTX 5070 Ti Laptop GPU: 24 of 49 layers on the GPU, about 11 tokens/s and 2–3 s per reply, instead of about 30–50 tokens/s with all layers on the GPU. The log says `Auto-fit: … MiB free < … MiB needed`. With a **Light Chat Model** set, the plugin loads that model instead; it needs less VRAM and replies faster. Cards with 16 GB or more keep the 12B on the GPU.
   - **Supported models:** only Gemma 4 models work (E2B, E4B, 12B and their fine-tunes): the prompts are made for them. Another model does not load, and **Get Model Error** says why.
   - **Light chat model:** for players whose GPU cannot hold the chat model (see *Which model loads* below). Use the QAT file: Google trained it for 4-bit files, and it finds more of the NPCs' memories than the ordinary E4B files, at the same speed.
3. Create the folders `Saved/LineageAI/Models` inside your project folder (next to the `.uproject` file) and put the files there. A full path also works if you keep them elsewhere. A download that stopped early leaves a smaller file: compare its size with the table.
4. Open **Edit → Project Settings → Plugins → LineageAI Settings → Model**:
   - set **Chat Model** to the chat model's file name (no path needed);
   - set **Light Chat Model** to the light model's file name, if you use one;
   - **Embedding Model** already defaults to `embeddinggemma-300M-Q8_0.gguf`.
5. Play the example (§2) to check that everything works.

That is all you need for the example. The rest of §1 is for your own game and for tuning: how the model starts, where it runs, and how it shares the GPU with your game. Read it when you build your own game.

**Licences:** Gemma 4 models are licensed under Apache 2.0. EmbeddingGemma is covered by Google's Gemma Terms of Use and Prohibited Use Policy. §12 says what this means when you ship a game.

**Packaging:**
- **Visual Studio:** the plugin contains C++ code, so packaging builds it into your game, even in a Blueprint-only project. Unreal creates the build files itself; you need Visual Studio 2022 with the "Game development with C++" workload.
- **Blueprint-only projects:** usually nothing to do. When a project enables a plugin that needs C++, Unreal packages it as a C++ project and builds LineageAI with it; the UE 5.8 Third Person template does this (tested with a Fab install). If packaging fails with "does not look like uproject file but no targets have been found", add one C++ class (see *Troubleshooting*).

### Starting the model
Call **Start Backend** on the LLM subsystem, for example in your Game Instance or in your game mode's BeginPlay.
- **Calling it again** while the model is loading or loaded does nothing (when it is loaded, **On Backend State Changed** fires again). A level that is opened again, such as a main menu, can call it safely; the model is loaded only once.
- **Loading time:** a few seconds. The first start after installing can take up to a minute, and on NVIDIA RTX 50, RTX 20 and GTX 16 cards a minute or more (see *Troubleshooting*).
- **When it is done:** **On Backend State Changed** fires (true = ready, false = failed or stopped). **Get Model State** (Stopped, Loading, Ready, Failed) tells you the same at any time, for example in a widget that opens later.
- **If it fails:** **Get Model Error** gives the reason as a sentence you can show, e.g. "Chat model not found: C:/…/Saved/LineageAI/Models/gemma-4-12b-it-IQ4_XS.gguf. Download the model …".
- **Stopping:** **Stop Backend** frees the VRAM.

The settings under **Model** fit most machines as they are:
- **Context Size** 8192;
- **GPU Layer Count** -1, which puts as many layers on the GPU as fit;
- **VRAM Safety Margin** 1536 MB, which is left free for the game. The plugin measures free VRAM once, when the model loads, and the game's textures and effects keep growing after that. If your game has heavy graphics, raise the margin to about what your levels need beyond the screen where **Start Backend** runs, or call **Start Backend** once the first level has loaded (see *Games with heavy graphics* below).

Expert options (backend, threads, flash attention, KV cache type) are under **Advanced**.

**Letting players choose** (for example a "run the AI on the CPU" option):
- Call **Set GPU Layer Count**, **Set Thread Count** or **Set Context Size**, then **Save Settings**. The change applies the next time the model loads: at the next game start, or after **Stop Backend** and **Start Backend**.
- A packaged game keeps the player's choice in `Saved/Config/Windows/GameUserSettings.ini` (section `LineageAI.PlayerSettings`) and applies it at every start; the log shows "Player settings applied".
- Only values that differ from your project's settings are stored, so a game update with new project settings still reaches players who never changed them.
- In the editor, **Save Settings** stores nothing: a change lasts until the editor closes, and **Project Settings** stay as they are.

### GPU, hybrid and CPU
**Get Model Placement** (LLM subsystem) tells you where the model ended up. The game can show it to the player or adapt to it.

| Placement | When | What to expect |
|---|---|---|
| **Gpu** | The whole model fits in free VRAM | Replies start within about a second. |
| **Hybrid** | Only part of the model fits; the rest runs on the CPU | Prompts are still read quickly. Replies are written at CPU speed for the CPU's share of the layers, so every layer that fits on the GPU helps. Keep **GPU Layer Count** at -1, which uses as many layers as fit. |
| **Cpu** | No usable GPU, or GPU Layer Count 0 | Slow with a 12B model (about 9–14 s per reply); set a **Light Chat Model** for these players. |

An **integrated GPU** (the graphics built into the processor) shares the system memory and is usually slower than the CPU: on a Ryzen desktop, the light model wrote 7 tokens per second there and 17 on the CPU. With **GPU Backend** on Auto, the plugin skips an integrated GPU and runs on the CPU. With **GPU Backend** set to Vulkan, it uses the integrated GPU, with the **Light Chat Model**.

When the model runs on the CPU, in whole or in part, the plugin saves CPU time in two ways:
- conversations read prompts with every core;
- NPCs choose destinations from your data without the model (in Hybrid placement such a choice held up the game's frames).

### The model and the game's frames
The model shares the graphics card with your game. Work nobody waits for, namely NPC choices and summaries of past conversations, therefore runs in small pieces with a short pause after each (at most 50 ms), so the game's frames keep going in between. On a fast card the work then takes about a quarter of the GPU's time. On a slower one, where a piece takes longer than the pause, it takes about half (Radeon RX 5700 XT). The work itself takes several times longer: an NPC choice about 1.5–2.5 s instead of 0.2–0.4 s, a summary 10–30 s instead of 4–8 s.
- **Full speed when something waits:** the player talks to the NPC whose summary is still running, the game skips time, or it saves. Conversation replies always run at full speed.
- **Reading ahead in pieces:** what the plugin reads while the player types (see below) goes to the GPU in pieces of 256 tokens, so the game's frames get the GPU in between. On the RX 5700 XT one batch of about 500 tokens made most frames slower than 33 ms while it ran.
- **A deadline for NPC choices:** a choice that waits longer than 10 seconds for the model (for example while a conversation is open, when choices do not run) is decided from your data, as on the CPU.
- **Console variables:** `LineageAI.LLM.BackgroundGpuShare` (percent, 25 by default; 100 = full speed), `LineageAI.LLM.ChoiceDeadline` (seconds; 0 = no deadline), `LineageAI.LLM.ReadAheadPieces` (1 by default; 0 = one batch).
- **Measuring:** every model job's line in the log ends with the game's frames while it ran, for example `Frames=412 longest=12ms >33ms=0 >50ms=0 >100ms=0`. `LineageAI.LLM.LogFrames 1` adds the frame times of every minute, to compare with the time when the model is idle.

Before each reply the model decides whether the line needs a memory lookup, on every placement. This check reads a short question, which the plugin reads while the player types (see below). After the line it takes about:
- 0.3 s per line in Hybrid placement;
- 0.3–0.6 s with the light model on the CPU;
- 1–2.3 s with the 12B on the CPU.

While the player reads a reply and types the next line, the plugin prepares the memory check and the memory lookup beside the conversation. Every reply then starts sooner, and one that needs a memory most: with the 12B on CUDA, after about 0.8 s instead of 1.7 s. On the GPU this preparation takes a fraction of a second. On the CPU it takes about 3–5.5 s with the light model and 9–19 s with the 12B on a Ryzen 5 9600X, and about 13 s with the light model on a Ryzen 5 3600. A line sent before it is done waits for the memory check's part. The lookup's part stops, keeps what it has read, and is finished only if the line needs a lookup. This needs VRAM on top of the **VRAM Safety Margin**: about 2 GB with the 12B and 0.2 GB with the light model. On the CPU it needs the same amount of RAM. When the room is missing, the check and the lookup are read after the line arrives; everything else works the same. In the editor, which itself uses several GB of VRAM, this is often the case even on a 16 GB card: the log then says `Recall branches: off, … below the … margin`.

### Which model loads
With a **Light Chat Model** set, the plugin loads it instead of the **Chat Model** when:
- the Chat Model would not fit entirely in free VRAM;
- the GPU is integrated; or
- the model runs on the CPU only.

The light model's own fit then decides its placement. If the light model's file is missing, the Chat Model loads and the log shows a warning. A **GPU Layer Count** above 0 always loads the Chat Model.

| Player's machine | Chat Model 12B IQ4_XS, Light Chat Model E4B QAT | Light Chat Model empty |
|---|---|---|
| GPU with 12 GB VRAM or more | 12B, Gpu | 12B, Gpu (Hybrid on 12 GB while the game or editor uses about 6 GB, see §1 *Installation*) |
| GPU with 8 GB VRAM | E4B, Gpu (Hybrid if the game itself uses a lot of VRAM): about 1 s per reply | 12B, Hybrid: about 8 s per reply; needs 32 GB RAM |
| No usable GPU, or only an integrated one | E4B, Cpu: about 4–5 s per reply (Ryzen 5 9600X), 7 s (Ryzen 5 3600) | 12B, Cpu: about 9–14 s per reply (Ryzen 5 9600X), 36 s (Ryzen 5 3600) |

The times were measured with the test runner, without a game running, on two PCs:
- **Ryzen 5 9600X** (6 cores, AVX-512), 32 GB DDR5-6000, GeForce RTX 5060 Ti 16 GB. Its lower CPU values are with AVX-512, the higher ones with AVX2 only.
- **Ryzen 5 3600** (6 cores, AVX2), 16 GB, Radeon RX 5700 XT 8 GB (Vulkan): the 8 GB row; the 12B in Hybrid had 24 of its 49 layers on the GPU.

A processor without AVX-512 (most Intel processors, Ryzen 5000 and older) reads prompts more slowly; one with fewer cores or slower memory, as in many laptops, takes longer. In the example game on the Ryzen 5 3600, the first words came after about 0.3 s on the GPU (1 s when the NPC looked something up), and after 2–2.5 s on the CPU (about 7 s with a lookup).

The CPU times assume the player takes a few seconds to read the reply and type the next line, while the plugin prepares the memory check and the lookup (see *The model and the game's frames*). A line sent sooner waits for part of that.

The light model finds fewer of the NPC's memories than the 12B, especially for vague questions. **Get Active Chat Model** and **Is Using Light Chat Model** (LLM subsystem) tell you which model loaded.

### Games with heavy graphics
The times above were measured beside the example village, which needs little of the GPU. In a game with detailed levels the plugin adapts on its own:
- **VRAM:** the **VRAM Safety Margin** stays free for the game. When the Chat Model does not fit entirely in the rest, the plugin loads the **Light Chat Model**; with even less room, part of the model runs on the CPU (Hybrid), or all of it. Replies take longer, but the plugin does not take the game's share.
- **GPU time:** NPC choices and summaries take only a share of the GPU's time, and reading ahead goes in pieces (see *The model and the game's frames*). Only a reply runs at full speed, because the player waits for it: in a game limited by the GPU, the frames slow a little for the second or two a reply takes. In the example village rendered at 200 % (limited by the GPU, about 100 fps), with 6, 5 or 2 GB of VRAM left for the model, choices and summaries made no frame slower than 33 ms.

For your game:
1. Compare the **Dedicated GPU memory** in the Windows Task Manager (*Performance → GPU*) on the screen where **Start Backend** runs and in your heaviest level. Raise the **VRAM Safety Margin** by the difference, or call **Start Backend** once the first level has loaded. Otherwise the game's later textures may not fit: Windows then moves memory to system RAM and the frames slow down, and in the worst case the game ends with a D3D12 error.
2. **Get Model Placement** tells you where the model ended up.
3. If replies cost too many frames, set a **Light Chat Model**, or offer players the CPU (**Set GPU Layer Count** 0: no GPU load, about 4–7 s per reply with the light model).
4. The log's frame values (see *The model and the game's frames*) show the effect in your game; `LineageAI.LLM.BackgroundGpuShare` lowers the share of the background work.

---

## 2. The example

The plugin comes with a small playable village that uses every part of LineageAI: a start screen, world creation, NPCs that walk around and talk, saving and time skips. Its Blueprints are commented, so you can read how each feature is wired and copy what you need.

### Playing it
1. Set the **Chat Model** first (§1).
2. In the Content Browser, open **Settings** and tick **Show Plugin Content**.
3. Open **Plugins → LineageAI → Example → Maps → L_LineageExample** and press **Play**.

The model loads in the background while the start screen offers:
- **Continue:** load the saved village (disabled before the first save);
- **New world:** create a village. **Village**, **Town** and **City** fill in the size; **Show advanced settings** shows the population and the birth and death rates;
- **Options:** graphics settings (see below);
- **Quit:** close the game.

A loading screen shows while the village is created or loaded. A message panel then reports how many people live in the village and how long it took. Results of the keys below (time skips, saving, events, statistics) appear in the same panel; the game pauses until you close it (**Close**, Enter or Space).

| Key | What it does |
|---|---|
| W A S D, mouse, Space | Move, look, jump |
| E | Talk to the NPC in front of you (type, then Enter; close the chat to end the conversation) |
| 1 / 2 | Let one hour / one day pass |
| T | Skip one year (deaths, marriages and births are simulated) |
| 3 / 4 | The nearest NPC gets a generated daily event / life event; the panel shows what happened and to whom |
| G | Database browser: every character, their family and traits |
| I | Population statistics (Get Population Summary) |
| P | Save |
| O | Options |

### Where to look

| Asset (`/LineageAI/Example/…`) | What it shows |
|---|---|
| `Core/BP_LineageExampleGameMode` | Start Backend, the start screen, new world and loading, the loading screens, Model State and Model Error, the clock, the year skip, saving |
| `Core/BP_LineageExamplePlayer` | Input, finding the NPC in front of the player, opening the chat |
| `Core/WBP_ExampleHelp` | The start screen (Continue, New world, Options, Quit), the New world panel (the overrides struct), the loading screen, the message panel, the key list and the Options panel (graphics quality, resolution scale, window mode and resolution, FPS, AI model, main menu, quitting) |
| `UI/WBP_SubtitleChat` | A conversation: Prepare Conversation, Request Chat with Character, streaming the reply, Archive and Clear Conversation |
| `UI/WBP_DatabaseBrowser` | The LineageAI Database Browser widget |
| `NPC/BP_LineageNPC`, `AIC_LineageNPC`, `BT_LineageNPC` | The character component, a body per gender, the behaviour tree with **Request LLM Goal** and **Arrive At Goal** |
| `World/BP_PopulationSpawner` | Spawning adults at their homes, removing NPCs who die |
| `World/BP_LineageDayNight` | Day and night from the plugin's clock (**World Hour**, **World Minute** and the world data asset's calendar): it turns the map's directional light into the sun along its arc (sunrise and sunset set by **SunriseAt** / **SunsetAt**, 6:00 and 20:00 by default), a dim moon at night, and switches on a lamp above every place marker from dusk to dawn. Place it in your own map and set **Sun** to your directional light. The map's unbound post-process volume `NightExposure` (Min EV100 1) keeps auto exposure from turning the night into day. |
| `World/DA_GreekVillageWorld` | A complete world data asset with places, name and trait tables, and curves |

The comment boxes in these Blueprints use three colours:
- **blue:** the part uses LineageAI nodes, and the comment names them;
- **white:** the example's own logic (input, UI, loading screens);
- **orange:** a hook for your own logic (BP_LineageNPC's OnChatStarted and OnChatEnded).

Every function, event and variable also has a tooltip and a category.

### Options
**O** (or **Options** on the start screen) opens the graphics settings. In the village the game pauses while they are open:
- the quality (Low, Medium, High, Epic, or **Auto-detect**);
- the resolution scale;
- the window mode and the resolution: Fullscreen and Borderless use the monitor's resolution, **<** and **>** pick a smaller or larger one (in a window, the sizes that fit the screen);
- an FPS counter;
- the AI model: **Auto** (as many layers on the GPU as fit) or **CPU only** (frees video memory for the graphics, but replies are much slower; set a Light Chat Model for such players). It shows where the model runs now (**Get Model Placement Text**) and applies at the next start (**Set GPU Layer Count** 0 or -1, then **Save Settings**). A packaged game keeps the choice for the player (see *Starting the model*). In the editor it lasts until the editor closes, and your Project Settings stay as they are.

**Main menu** (in the village only) opens the level again, which brings back the start screen; the model stays loaded. **Main menu** and **Quit game** do not save the world: **P** saves.

The settings are stored in the player's `GameUserSettings.ini` and apply at once. Lower settings also leave more video memory for the model. It decides between GPU and CPU when it loads, so restart the game after lowering the quality.

In the editor, a quality change made in Play also changes the editor viewport's quality until you change it back (**Settings → Engine Scalability Settings**).

### The database browser
The **LineageAI Database Browser** is a ready-made widget that lists every character of the open save: search by name, age, gender, life status and traits; each character's general information, traits, and relationships (spouse, parents, children, siblings). The example opens it with **G** (`UI/WBP_DatabaseBrowser`).

**Adding it to your game:**
1. Create a **Widget Blueprint** (User Widget). In the Designer, search the **Palette** for *LineageAI Database Browser* and drag it onto the canvas. Set its slot's anchors to fill the screen (Anchors: the full-screen preset; all offsets 0), and tick **Is Variable**.
2. Show the widget with **Create Widget** and **Add to Viewport**, then **Set Input Mode UI Only** and **Set Show Mouse Cursor** (ticked) on the player controller, so the mouse works in the list.
3. Select the browser in the widget's *Variables* and bind its events with the **+** buttons at the bottom of its Details panel:

| Event | Parameter | What to do |
|---|---|---|
| **On Database Closed** | none | The browser's *Close* button was clicked: **Remove from Parent**, **Set Input Mode Game Only**, hide the cursor. |
| **On Character Selected** | Character ID | A character was clicked. Call **Set Spawn Button State** with whether that character has an actor in your level, so the button reads *Spawn* or *Despawn*. |
| **On Spawn Character Requested** | Character ID | The *Spawn* / *Despawn* button was clicked. Spawn an NPC for that character (or remove it), then call **Set Spawn Button State** and **Force Refresh List**. |

If you don't need the spawn button, bind only *On Database Closed*; the button then does nothing.

The list is read from the save file, so characters born since the last save appear after the next save (the filter *Spawned In World Only* reads the characters in memory instead). The details of a selected character are always current.

### Using it in your game
- **Copying:** right-click the assets you want and choose **Asset Actions → Migrate**, or duplicate them into your project's `Content`, then change the copies. Don't edit the plugin's own example: a plugin update replaces it.
- **Your world:** create your own world data asset (§3) and place **Lineage Location Actors** for your places (§7). Set the spawner's and the game mode's world data asset to it.
- **Packaging the example:** add `L_LineageExample` to **Project Settings → Packaging → List of maps to include in a packaged build**, or make it the **Game Default Map**. Put the models in the packaged game's `<Game>/<ProjectName>/Saved/LineageAI/Models/` folder.

---

## 3. The world data asset

Create one **LineageAI World Data Asset** (right-click → Miscellaneous → Data Asset) for each world.

**The quickest start** is a copy of the example's asset: drag `Example/World/DA_GreekVillageWorld` from the plugin's content onto a folder of your project and choose **Copy Here**. It comes filled in, and its tables (names, traits, trait groups) and curves keep working from the plugin's folder. To change names or traits, copy those tables the same way (`DT_MaleNames`, `DT_FemaleNames`, `DT_Surnames`, `DT_TraitTable`, `DT_TraitGroups`) and set your copies in **Simulation Defaults**. The [Tutorial](Tutorial.md) §2 walks through it.

The asset holds:

| Section | What to fill in |
|---|---|
| **Locations** | Every place NPCs know: display name, a short description, public (market, tavern) or private (each NPC's own home), preferred hours, occupations drawn to it, base weight. The description is what NPCs say about the place, so put the directions there ("Follow the lane east out of the square and cross the stone bridge."). |
| **Simulation Defaults** | Data tables for traits, trait groups, male names, female names and surnames; mortality, fertility and marriage rates; the world description and what must never appear ("Nothing modern: no guns, engines, ..."). |
| **LLM Samplers** | Temperature and related settings for dialogue and summaries. The defaults suit Gemma 4. |
| **Goals** | How NPCs choose where to go next (see §10). |
| **Calendar** | Hour length, day length and months (see §8). The default is the Gregorian calendar with 24-hour days. |
| **Occupations** | The occupations NPCs can have. |
| **Knowledge** | Knowledge assets with quest information and secrets (see §6). |

### Data tables
- **Traits** (`FCharacterTrait` rows) describe what an NPC is like. Each row has:
  - a display name for the player's UI (**Get Trait Display Name** turns a character's trait ID, such as `HairColor_Bald`, into it: "Balding");
  - a **Persona Directive** (how the NPC acts: "You hold firm opinions and rarely admit you are wrong.");
  - inheritance: dominance and inheritance weight;
  - **Mutation Chance**: the chance that a child has the trait although neither parent does;
  - incompatible traits and a trait group. An incompatibility works both ways: listing it on one of the two traits is enough.
- **Trait Groups** (`FTraitGroupDefinition`) set the group rules:
  - *Mandatory Exclusive*: exactly one per character, e.g. an eye colour;
  - *Optional Exclusive*: at most one;
  - *Max Limited*: up to N.
- **Names** (`FLineageNameRow`): one name per row, in three tables (male first names, female first names, surnames).

---

## 4. Starting, saving and loading

The easiest way is the **"… And Wait"** nodes. Each one starts the operation and continues on **On Success** or **On Failure** (with a message) when it is done:

| Node | What it does |
|---|---|
| **Start New Simulation And Wait** | Creates a new save from your world data asset's defaults plus the overrides you tick. It generates *Founder Families* couples and simulates *Simulation Years* of history: births, marriages, deaths and inherited traits. |
| **Load Simulation And Wait** | Loads a save. Leave **Save Name** empty for the Database subsystem's **Active Save Name**. The world data asset is found from the save, or you pass one. |
| **Save Simulation And Wait** | Writes everything that changed since the last save, into the save the world was started or loaded from (leave **Save Name** empty for it). Another save name fails, since that file would get only the changes; to keep a copy of a world, copy its file in `Saved/LineageAI/DB`. If the player has just walked away from a conversation, the NPC's memory of it is written first, so it is in the save (on a GPU this adds a second or two). |
| **Advance Time And Wait** | Simulates whole years, e.g. for a time skip. It fires no per-character events; see §9. A conversation the player has just left is written to memory first. |

The same operations exist as plain functions on the Population subsystem:
- **Start New Simulation (Overrides)**;
- **Start New Simulation (Full Settings)**, which takes a complete settings struct;
- **Load Simulation Async**;
- **Save Simulation Async**;
- **Advance Time Async**.

These report through the event **On Async Operation Finished** (job type, success, message). A new simulation reports *Simulation* when its history is done, or *Generation* with 0 years or when it fails to start.

The operations run in the background, one after another. While **Is Busy** is true, don't change characters.

**If the game closes during an operation:**
- **During a new world's history:** the history stops, and the save holds only part of a world. It is marked as unfinished: loading it fails with a message that says so ("…was never finished…"), and the file is deleted. Start a new world then. The example game mode shows the start screen again with this message (`ReturnToStartScreen`); handle a failed load the same way in your game.
- **During a time skip:** the skip stops, and the save keeps the state from before it.
- **During a load or save:** the game finishes the database work first (usually well under a second, a few seconds for very large worlds).
- **While the model loads:** the load stops, and the game closes normally.

A save is one SQLite file in `Saved/LineageAI/DB/`, with an empty `<save>.db-journal` beside it: if the game crashes while it writes, the journal returns the save to its last complete state the next time it opens. For a load menu:
- **Get Save Files** lists the saves;
- **Delete Save File** removes one (and its journal). To copy or back up a world, copy its `.db` file while the game is closed.

After each world creation and time skip, the Output Log shows how long it took, for example `[Simulation] 50 year(s) simulated in 2.1 s, saved in 0.8 s: 10213 living, 2950 died.`

To pick villagers to spawn, **Get Random Alive Character IDs** (Database subsystem) takes a count and an optional **Min Age** (e.g. 18 to leave out children).

**World Seed** (in Simulation Defaults): with the same seed and settings, the same village is generated and the same days play out. 0 picks a new random seed for every new game. The seed in use is stored in the save.

**Population Carrying Capacity** is a soft limit:
- **How it works:** above it, each married woman's yearly birth chance is divided by population ÷ capacity. With twice as many people as the capacity, half as many children are born.
- **Where the village ends up:** the village grows until births and deaths balance. That can be well above the capacity: with the example's rates, a capacity of 300 left 654 people after 50 years.
- **Choosing a value:** use it as the size where growth should slow down, not as a hard maximum. Deaths are not raised.

---

## 5. Conversations

### The character component
Add a **LineageAI Character Component** to each NPC actor and set its **Character ID** to the character it plays.
- **Character IDs:** get them from **Get Random Alive Character IDs** (Database subsystem) or from your own spawning logic.
- **Where the NPC stands:** to place a spawned NPC at its home marker, call **Initialize Spawn Location**. Keep **Set Current Location Name** up to date as the NPC moves; the NPC uses it to know where it is. The behaviour tree tasks do this for you.
- **Names in your UI:** **Get Character Full Name** (with Get Character Data) gives "First Surname".

### Talking
1. Call **Request Chat with Character** with:
   - the conversation so far (**Get Conversation History** on the component; empty for a new conversation);
   - the player's line;
   - the current time (**Get Timestamp**).
2. Bind the returned task's events:
   - **On Stream Update**: each new piece of the reply as it is generated. Append the pieces to show the reply word by word.
   - **On Success**: the whole **Reply**. The history is updated.
   - **On Failure**: no reply; the message's **Content** says why (e.g. the model is not loaded).
3. When the player walks away, call **Archive and Clear Conversation**.
   - **Coming back:** if the player returns within **Archive Grace Seconds** (45 s by default), the conversation continues. Whatever changed for the NPC in between (an event from **Request Daily Event**, a new trait, a place it visited) is added to its prompt at that moment.
   - **Otherwise:** the NPC writes a memory of it: what was said, the player's name if they gave it, and anything left open.
   - **Saves and time skips** don't wait for the 45 s. **Save Simulation Async**, **Advance Time Async** and an **Advance Clock** of an hour or more write the memory right away. After a time skip, the old conversation is not continued.

To show a "thinking" indicator, bind **On Token Generation State Changed** on the LLM subsystem. It turns on once when a turn starts and off once when it ends.

**Prepare Conversation:** call it on the component when the player starts talking to an NPC, for example when the chat box opens.
- **What it does:** the model reads the NPC's persona while the player types, so the first reply comes sooner.
- **How much it saves:** a fraction of a second on a GPU; many seconds on a CPU or in hybrid mode.
- **If the player says nothing:** call **Archive and Clear Conversation** as usual. It also stops the preparation, so the model is free for the next NPC right away.

### What the NPC sees
Each NPC's prompt has the following sections:
- **identity**: name, age and occupation;
- **WORLD**: your world description;
- **PLACES YOU KNOW**: the public places, plus the NPC's own home;
- **PERSONALITY**: from its traits;
- **FAMILY**: names, ages and who has died, with when;
- **RECENT DAYS**: yesterday's digest and today so far;
- **NOTABLE LIFE EVENTS**: the newest ones;
- **THE PERSON IN FRONT OF YOU**: what it knows about the player, and earlier conversations.

On every turn the NPC also gets a short private note: the time, where it is, and what it recalls for this line. A conversation is self-contained: what happens in the world while it lasts reaches the NPC afterwards.

### How long NPCs remember the player
**Within one long conversation:** when the conversation outgrows the model's context, the oldest exchanges become the NPC's notes. The notes keep the player's name, the first 4 things the player said about themselves (usually the introduction) and the 8 newest. A test of 500 lines with one NPC broke nothing, and replies came as fast at line 500 as at line 1. Deep in such a conversation the 12B sometimes starts writing its own thoughts after an answer ("/thought"). The plugin cuts the reply there, so the player never sees them and the NPC does not pick up the habit. The log then says `the reply began writing the model's thoughts`.

NPCs forget the player over time, and slower the better they know them. Every conversation adds to the NPC's familiarity with the player:
- **Length:** under 5 exchanges 0.5; 5 to 9 exchanges 1; 10 to 19 exchanges 2; 20 or more 3.
- **Same day:** coming back the same day counts half.

| Familiarity | Remembered clearly | Then faintly | Forgotten after |
|---|---|---|---|
| below 3 (a few chats, e.g. two conversations of 5 exchanges) | 1 month | knows they met before, but not the name or what was said | 6 months |
| 3 to 5 (three real conversations on different days, or one long talk of 20+ exchanges) | 1 year | knows the name and the last conversation | 5 years |
| 6 or more | always | (only "you last spoke 3 years ago") | never |

- **Forgotten** means a stranger again: the prompt and recall leave out the old conversations, and the name is only known again if the player gives it. Familiarity then starts over.
- **Nothing is deleted.** The conversations stay in the save, and only what the NPC is shown changes.
- **In your game:** **Get Player Acquaintance** (Population subsystem) gives:
  - the level (Stranger, Faint, Clear, Close);
  - the familiarity;
  - the days since the last talk;
  - the player's name as the NPC remembers it.

  Use it for a "knows you" marker or for dialogue options. Knowledge conditions can read the familiarity from custom data (`PlayerFamiliarity`).
- **Player Memory Duration Scale** (Conversation, Advanced) scales all the times: 2 doubles them, 0 means NPCs never forget the player.

---

## 6. Memories, knowledge and secrets

### Recall
When the player asks about something, the NPC works out what the line is about and looks it up in its memories:
- **people**: names, or relations such as "your cousins" or "Elena's father";
- **a time**: "yesterday", "last spring";
- **a place**: "where is the mill?";
- **a topic**: searched by meaning with EmbeddingGemma.

The newest conversations with the player are in the NPC's prompt anyway (**Max Past Conversations In Prompt**, 3 by default). Older ones are found by meaning, and the lookup is shown their sentences that share words with the player's line first, so a detail from months ago can still be found.

What it finds goes into the private note, at most **Max Recall Note Chars** (480 by default). A memory that does not fit whole gives its best-matching sentences to the room left.
- **No invented facts:** the NPC answers from that note and doesn't invent the rest.
- **Nothing found:** questions it has no memory for get an honest "I don't know".
- **Small talk** skips this step and costs nothing extra.

### Adding memories during play
**Add Memory** (Memory subsystem) gives one NPC a memory (`FLineageMemorySpec`):
- **Text**: what the NPC remembers, in its own words: "I saw Rafael near Elena's stall the afternoon the necklace went missing."
- **Visibility**:
  - *Shareable*: the NPC tells anyone who asks.
  - *Private*: the NPC shares it only when the player asks about it directly.
  - *Secret*: the NPC never tells it until **Reveal Flag** is set.
- **Topic Label** and **Deflection Hint**: for secrets, what the topic is called and how the NPC avoids it ("change the subject to the harvest").
- **Reveal Flag**: a gameplay tag. **Set World Flag** with that tag unlocks the secret.

**Remove Memory** takes the memory away again. **On Memory Shared** and **On Memory Withheld** fire when an NPC tells a memory or keeps it back. Use them for quest progress.

### Knowledge assets
For information several NPCs should have, such as quest hints, rumours and lore, create a **LineageAI Knowledge Asset** and add it to the world data asset. Each entry has:
- **Fact**: the information, as the NPC would know it.
- **Audience**: everyone, or only some occupations or traits.
- **Unlock Conditions**: a world flag, a number of earlier conversations with the player, knowing the player's name, or a custom data value on the NPC. For other rules, make a Blueprint child of **LineageAI Knowledge Condition** and override **Is Satisfied**.
- **Locked Behaviour**: *Deflect* (the NPC knows the topic exists but avoids it) or *Hide* (it acts as if it knows nothing).
- **Always In Context**: the fact is always in the NPC's prompt, up to **Max Persona Knowledge Chars**.

**Grant Knowledge** and **Revoke Knowledge** add or remove an entry for one NPC. **On Knowledge Surfaced** and **On Knowledge Deflected** report what happened.

---

## 7. Places

NPCs know the places in the world data asset's **Locations**:
- every public place;
- their own private place (their home, linked through custom data such as `HomeID`).

They describe a place only from its description. Asked about a place that does not exist ("the old mill road"), they say they don't know it. A place asked about with its words in another order or with one word more or less ("the square market", "the market") is still found. They don't deny the player's own places ("my cottage", "the meadow behind my cottage?", "the field I bought"), also when the lookup turns the player's "my" into "your", the village itself ("this town"), or a place from their past conversations with the player.

For distances, place a **Lineage Location Actor** in the level for each place:
- **Category Source**: your world data asset.
- **Location Category**: the place's display name.
- **Location ID**: a unique ID. For homes, this is the ID stored in the character's custom data (e.g. `HomeID = House_03`).

Markers in streaming levels and World Partition cells count from the moment their level is loaded, and stop counting when it unloads.

When the player asks the way:
- **Distance:** the NPC is told how far the place is from where it stands. The scale goes from "you are there" through "a short walk" and "a few minutes' walk" to "a long walk" and "far away".
- **Landmark:** the nearest other public place is named as one.
- **Places with Base Weight 0** (a chapel, a monument) are known and can be described, but NPCs never choose to walk there.

A public place can have several markers, for example a large market. The **Request LLM Goal** task's **Selection Strategy** then picks one:
- *Random*;
- *Nearest*;
- *Least Occupied*: the marker with the fewest pawns within 6 m.

---

## 8. The calendar

The world data asset's **Calendar** sets:
- **Minutes Per Hour**;
- **Hours Per Day**;
- the **Months**, each with a name and a number of days. There are no leap years.

Everything follows it:
- the clock;
- birthdays and ages;
- "yesterday" and "three years ago";
- the part of the day (morning, afternoon, evening, night, as shares of the day);
- the month names NPCs use;
- New Year.

The default is 60-minute hours, 24-hour days and the 12 Gregorian months. Change it only before starting a new game: dates in a save are counted in the calendar it was made with.

**Format Date** turns a date into text for your UI ("14 March, year 12"). **Get Day Number** and **Get Date From Day Number** convert between dates and day numbers; the difference of two day numbers is the days between them.

### The clock
Call **Advance Clock** with in-game minutes from your time of day, for example a few minutes per second of play.

Each midnight runs on the game thread, so with a large population it takes a moment.
- **The Output Log** shows how long, for example `[Simulation] Midnight of 01/01/0101 handled in 40 ms for 215530 living.`, and `[Memory] 812 day digest(s) written for 01/01/0101`.
- **The digests** themselves are listed with `Log LogLineageAI Verbose` (console).
- **Skipping hours or days:** show a loading screen first and advance the clock a frame later (the example does this).

**Register Time Provider** lets your game supply its own time text for the language model ("the third bell after dawn"). Records are always stamped with **Get Timestamp** (`DD/MM/YYYY HH:MM`), so they stay readable as dates.

---

## 9. Daily life

**Advance Clock** runs the daily simulation at every midnight:
1. Each character's events of the day become one **day digest** ("08:15 found a rare gentian; 09:40 traded honey (places: Mill)"). NPCs recall digests later as "what did you do yesterday / last week".
2. Characters whose birthday it is get one year older.
3. Deaths, marriages and births are rolled with the daily share of the yearly rates in Simulation Defaults. Each one then happens at its own minute of the day as the clock passes it.
4. The families hear about it in their daily log ("brother Gabriel died", "daughter Clara married Marcus Pires", "a grandson, Bento, was born to Luisa and Miguel"). NPCs mention it when asked.

New Year only changes the year.

### Your own events
- **Add Daily Event**: something that happened today ("cut her finger on a sickle"). It goes into tonight's digest.
- **Record Place Visit**: the NPC went somewhere today.
- **Add Life Event**: a permanent milestone ("Became foreman of the copper tunnel crew.").
- **Kill Character**, **Marry Characters**, **Birth Child**: the same events the simulation rolls, at the time you choose.
- **Request Daily Event** and **Request Major Life Event**: the model invents a fitting event for the character. A major life event can also give them a new trait.
- **Request Daily Event And Wait** and **Request Major Life Event And Wait**: the same, but they continue when the event is added. **On Success** gives the event in the character's own words ("I carried baskets of ore from the mine."), so you can show it to the player; **On Failure** gives the reason (the character is dead, or the model is not loaded). The example's keys 3 and 4 use them.
- **Get Day Digest**: what a character remembers of one day (the day's number from **Get Day Number**).

### Events for your game
**On Character Died**, **On Character Born** and **On Characters Married** fire for the daily simulation and for **Kill Character**, **Birth Child** and **Marry Characters**.
- **A character died:** remove or hide its actor.
- **A child was born:** spawn the newborn if you show children.

**Advance Time Async** does not fire them; it reports only **On Async Operation Finished** (job type Simulation) when the years are done. After a time skip, check your spawned actors again: remove those whose character is no longer alive (**Get Character**, then *Is Alive*). The example's spawner does this.

**Apply Simulation Modifier** changes the rates while the game runs, for a plague or a good harvest.

---

## 10. Where NPCs go

The **Request LLM Goal** behaviour tree task picks the NPC's next destination. It combines:
- the model's judgement of the character: personality, occupation, family, time of day, recent places;
- a prior from your data: preferred hours, occupations drawn to a place, a penalty for the place it just left.

The result goes into the blackboard:
- the goal;
- the target location marker;
- a point to walk to;
- for *Stay*, how long to idle.

**Spreading a crowd:** to spread NPCs over a square instead of one spot, give the place an **Arrival Radius** (world data asset → Locations, advanced). The task then writes a random reachable point within that distance of the marker to its **Target Vector** key, and your **Move To** should use that key. With 0, every NPC walks to the marker itself.

**Arriving:** **Arrive At Goal** marks the NPC as arrived, which records the visit for the day digest.
- **Crowded places:** give **Move To** an **Acceptable Radius** of about 50 cm, so an NPC whose point another NPC already stands on stops beside it.
- **Failed moves:** a move that fails within 1 m outside the place's Arrival Radius still counts as arrived. One that ends farther away logs `did not reach`, and the NPC decides again.

**How many NPCs:** every NPC in the level asks the model where to go next, about every 3–4 minutes with the example's Goals settings.
- **The model's share:** with the example's 12 NPCs, the light model on a Radeon RX 5700 XT spent 30–50 % of its time on these choices, which leaves room for about two to three times as many (25 to 35 NPCs on such a card).
- **Beyond that:** more choices wait past the 10-second deadline and come from your data alone, so NPCs still go somewhere sensible.
- **Conversations:** they don't get slower. The player's line stops a running choice at once.
- **Actors:** each NPC in the level also costs frame time for its movement and animation, like any character.
- **The rest of the population** lives on in the simulation without an actor. The example map's spawner puts 12 in the level (**Initial Population Size**; the spawner Blueprint's default is 32) and allows up to 150 (**Max Population Size**, for the database browser's Spawn button).

Tune both tasks in the world data asset's **Goals** section; turn off **Use LLM** to let NPCs choose from your data alone. Your behaviour tree decides what an NPC in a conversation does; the component's **Is in Conversation** tells you.

### Setting up the behaviour tree
The NPC needs a Character with a **LineageAI Character Component**, an AI controller that runs the tree (**Run Behavior Tree** in *Event On Possess*), and **Auto Possess AI** set to *Placed in World or Spawned*.

**Blackboard keys** (the names are free; the tasks are pointed at them in their Details panel):

| Key | Type | Written by | Read by |
|---|---|---|---|
| CurrentGoal | String | Request LLM Goal: the place's Action Tag without brackets (`GoMarket`), or `Idle` to stay | your Idle branch; cleared by Arrive At Goal |
| TargetLocation | Object (Base Class: Actor) | Request LLM Goal: the chosen place marker; cleared on *Idle* | Arrive At Goal; your Travel branch's condition; cleared on arrival |
| RandomizedTargetPoint | Vector | Request LLM Goal: a reachable point within the place's **Arrival Radius** | **Move To** |
| IdleSeconds | Float | Request LLM Goal: how long to stay (Goals → Idle Seconds) | **Wait Blackboard Time** |
| IsTalking | Bool | your NPC when a chat opens and closes | the condition that pauses the tree |

**The example's tree** (`NPC/BT_LineageNPC`; children run left to right):

```
Selector
├─ Selector "Active NPC Behavior"   ◆ Blackboard: IsTalking Is Not Set (Observer aborts: Self)
│  ├─ Sequence "Travel"             ◆ Blackboard: TargetLocation Is Set
│  │     Move To (RandomizedTargetPoint, Acceptable Radius 50) → Arrive At Goal → Wait 180 s ± 60
│  ├─ Sequence "Idle"               ◆ Blackboard: CurrentGoal Is Equal To "Idle"
│  │     Wait Blackboard Time (IdleSeconds) → Set String Key (CurrentGoal, empty)
│  └─ Sequence "Pick New Goal"
│        Request LLM Goal
└─ Wait 5 s                          (runs while the NPC talks)
```

Request LLM Goal's **Idle Seconds** key is optional: without it, the task itself waits out a *Stay* before it finishes. The [Tutorial](Tutorial.md) §5 builds this tree click by click.

---

## 11. Blueprint API at a glance

Every node is in the node menu under **LineageAI**, grouped as below. Nodes under **Advanced** work on the save file or the population directly; they are for tools and special cases, and their tooltips say what to watch out for. The [API Reference](ApiReference.md) describes each node with its inputs and outputs.

| Group | Nodes |
|---|---|
| Simulation | Start New Simulation And Wait, Load Simulation And Wait, Save Simulation And Wait, Advance Time And Wait, Start New Simulation (Overrides), Start New Simulation (Full Settings), Load / Save Simulation Async, Advance Time Async, Apply Simulation Modifier, Get Simulation Settings, Is Busy |
| Time | Advance Clock, Get Current Date, Get Timestamp, Get Current Time Context, Register Time Provider, Get Day Number, Get Date From Day Number, Format Date, World Year / Month / Day / Hour / Minute |
| Characters | Get Character, Get Character Profile, Get Player Acquaintance, Add Character, Update Character, Birth Child, Kill Character, Marry Characters, Divorce Character, Find Siblings, Add Sibling, Set / Get Character Custom Data, Set / Get Character Occupation, Create Character, Get Character Full Name; component: Get / Update Character Data. To change single fields of a character struct, use the engine's **Set Members in CharacterData** node. |
| Characters · Queries | Get Random Alive Character IDs, Find Characters by Criteria, Find Characters with Traits, Get Trait Display Name, Get Character Count, Get Population Stats, Get Population Summary |
| Memory | Add Life Event, Add Daily Event, Add Conversation Summary, Record Place Visit, Get Day Digest, Request Daily Event, Request Major Life Event, Request Daily Event And Wait, Request Major Life Event And Wait, Add Memory, Remove Memory |
| Knowledge | Set / Clear / Has World Flag, Get World Flags, Grant / Revoke Knowledge |
| Dialogue | Prepare Conversation, Request Chat with Character, Archive and Clear Conversation, Get / Clear Conversation History, Is in Conversation, Request Character Chat |
| Model | Start Backend, Stop Backend, Get Model State, Get Model Error, Get Model Placement, Get Model Placement Text, Get Active Chat Model, Is Using Light Chat Model, Is Generating Tokens |
| Settings | Get LineageAI Settings, Get / Set Context Size, GPU Layer Count, Thread Count, Save Settings, Get Max System Threads |
| Saves | Get Save Files, Delete Save File, Active Save Name |
| World | Set / Get World Data Asset, Get Available Location Options, Get Available Occupations |
| Locations | Get Markers by Category, Find Marker by ID, Resolve Location, Rebuild Index; location actor: Get Location Display Name / ID / Category; component: Get / Set Current Location Name, Get / Set Current Destination Name, Initialize Spawn Location |
| Events | On Async Operation Finished, On Character Died, On Character Born, On Characters Married, On Memory Shared, On Memory Withheld, On Knowledge Surfaced, On Knowledge Deflected, On Backend State Changed, On Token Generation State Changed |
| Database browser widget | Set Spawn Button State, Force Refresh List; events On Character Selected, On Spawn Character Requested, On Database Closed (§2) |
| Debug | Get KV Cache Usage, Get Active World Data Asset |
| Advanced | Unload Simulation, Clear Population, Remove Character, Update Simulation Settings, Assign Starting Traits (random starting traits for a character you create), Get Character From Database |

---

## 12. Shipping a game with LineageAI

**Model files:** your game must bring the GGUF files along.
- **Size:** 6.4 GB for the 12B, 4.2 GB for the light model, and 334 MB for EmbeddingGemma.
- **How to deliver them:** your installer can place them in the game's `Saved/LineageAI/Models/`, or you can set full paths in the settings. You can also download them on the first start.
- **Plan for the size:** in your store page's system requirements and in your patches.

**Licences you pass on:**
- **Gemma 4** (Apache 2.0): include the licence text and Google's notice with your game.
- **EmbeddingGemma** (Gemma Terms of Use): pass the use restrictions of the Gemma Terms and the Prohibited Use Policy on to your players, for example in your EULA. Include the notice "Gemma is provided under and subject to the Gemma Terms of Use found at ai.google.dev/gemma/terms".
- **The plugin's third-party files** (llama.cpp, SQLite, the NVIDIA CUDA runtime, the LLVM OpenMP runtime): their licences are listed in `ThirdPartyNotices.md` and next to the files in `Source/ThirdParty`.

This is not legal advice; read the licences for your case.

**AI-generated content:** NPC dialogue is written by a language model while the game runs.
- **Stores ask about it:** Steam, for example, asks about live-generated AI content and the guardrails against illegal content when you submit a game. Plan your answer before you publish.
- **What the plugin offers:**
  - the world's **Negative Constraints**;
  - **Banned Dialogue Characters** (no stage directions or markup);
  - the reply text in **On Success** before you show it, where your game can filter or replace it;
  - the player's line, which your UI can check before it calls **Request Chat with Character**.

**Players' hardware:**
- **The table:** see the *Which model loads* table in §1.
- **The light model:** set a **Light Chat Model**, so players without a large GPU still get quick replies.
- **System requirements:** state the VRAM needs (about 8 GB for the 12B) in your system requirements.

**First start:** antivirus software checks new DLLs the first time they load, which can take up to a minute.
- **NVIDIA RTX 50, RTX 20 and GTX 16 cards:** the graphics driver also prepares the model's GPU code on the first start and after each driver update, which can add a minute or more (see *Troubleshooting*). RTX 30 and RTX 40 cards don't need this. A loading screen that tells players the first start takes longer keeps them from quitting.
- **Code-sign** your game's binaries, including the DLLs in `Plugins/LineageAI/Source/ThirdParty/LlamaCpp/Bin`.
- **Start the model early**, while the main menu is open.

**Packaging:**
- **Visual Studio 2022** must be installed (§1).
- **Maps:** add your LineageAI maps to the maps to cook.
- **Saves** go to `Saved/LineageAI/DB/` in the player's game folder.

---

## 13. Troubleshooting

| Problem | What to check |
|---|---|
| NPCs never answer | Was **Start Backend** called, and is **Get Model State** Ready? **Get Model Error** says why the model failed to load. The Output Log shows `[LLM Runtime]` lines with the model file, backend and VRAM. `LineageAI.LLM.Status` prints the current state. |
| NPCs slide without a walking animation | Tick **Use Acceleration for Paths** in the NPC's Character Movement (search the Details panel for it). Animation Blueprints like the template's play the walk only while the character accelerates; AI movement without this option sets the speed directly. The example's NPC has it ticked. |
| The example map is not in the Content Browser | Tick **Show Plugin Content** in the Content Browser's **Settings**. |
| The first start after installing takes up to a minute | Antivirus software (for example Microsoft Defender) checks the plugin's DLLs the first time they load. The log then says `Loading the llama.cpp libraries took … s`. It happens once per new copy of the files: after installing or updating the plugin, and on a player's first start of your game. Later starts take a few seconds. For a shipped game, code-sign your binaries, including the DLLs in `Plugins/LineageAI/Source/ThirdParty/LlamaCpp/Bin`. Signing does not always remove the check, but it helps. Call **Start Backend** early (for example when the main menu opens), so the wait overlaps with the menu. |
| The first start on an NVIDIA RTX 50, RTX 20 or GTX 16 card takes a minute or more, and the loading screen seems stuck | The plugin's CUDA library contains ready-made GPU code for RTX 30 and RTX 40 cards. For other NVIDIA cards, the graphics driver translates it on first use: while the model loads and during the first replies. This takes from about 20 s to over a minute, and longer on a laptop running on battery. Don't stop the game; it is still working. The driver keeps the result, so later starts are fast, until the next graphics driver update, which repeats the wait once. RTX 30 and RTX 40 cards, AMD and Intel cards (Vulkan) and the CPU don't have this wait. Call **Start Backend** early, so the wait overlaps with the menu. |
| Windows Firewall asks for network access when the game starts | The request comes from Unreal Engine, not from LineageAI: every Development build listens for the Unreal Insights profiler on a network port. Click **Cancel**; everything works the same. Shipping builds don't do it, and LineageAI does not use the network. |
| Packaging fails with "does not look like uproject file but no targets have been found" | The project is Blueprint-only and the plugin is in its `Plugins` folder, where Unreal counts it as on by default and does not build it into the game. Add one C++ class (**Tools → New C++ Class**, any parent, e.g. None) and package again. |
| Loading reports "The world in '…' was never finished" | The game was closed while that world was being created (§4). The unfinished save was deleted; start a new world. |
| A player's AI or model setting is gone after a restart | Call **Save Settings** after the **Set …** nodes. It stores the choice only in a packaged game (in `GameUserSettings.ini`), not in the editor (§1). |
| The packaged example starts with an empty level | Add `L_LineageExample` to the maps to cook, or make it the Game Default Map (§2). |
| The model loads on the CPU and is slow | The log shows `Backend=CPU`. Update the GPU driver, or set **GPU Backend** to Vulkan under Advanced. Free VRAM: the editor and the game share it; lower graphics settings help too. |
| Out of VRAM | Lower **Context Size** (6144), use a smaller quantization, or set **GPU Layer Count** to a number below the model's layer count. |
| The game lags heavily once the AI model is ready | Video memory is full: Task Manager → Performance → GPU shows *Dedicated GPU memory* near its limit. The model, the editor, the running game and other programs share it; when it is full, Windows moves graphics data to normal memory, and the game and the replies slow down. Close other programs that use the GPU, set **Chat Model** to the light model (E4B) while you work in the editor, or raise **VRAM Safety Margin** (for example to 3072 MB): Auto then keeps some layers on the CPU, so replies are slower but the game runs smoothly. |
| The game stutters while NPCs choose where to go or a conversation is summarised | The log lines `[LLM] Job#… Low_Goal` (choices) and `Medium_Summary` (summaries) end with the frames while they ran: many over 33 ms confirm it. Lower `LineageAI.LLM.BackgroundGpuShare` (for example to 10), so this work takes less of the GPU's time. That helps on a fast card; on a slower one the job lines show `pause=` of about 50 ms per piece, the longest pause, and lowering the share changes little. There a smaller `LineageAI.LLM.BackgroundPiece` (16 by default, for example 8) shortens each piece. If **Get Model Placement** says Hybrid, free VRAM so the whole model fits: lower graphics settings, close other programs that use the GPU, or set a **Light Chat Model** (about 3.5 GB of VRAM on top of the **VRAM Safety Margin**). |
| The game stutters briefly while an NPC replies | Expected: a reply runs at full speed on the GPU your game also uses, for a second or two (§1 *The model and the game's frames*); the log's `High_Chat` lines show the frames. It is stronger in the editor than in a packaged game. A GPU-heavy game can use the light model, or let players run the model on the CPU (§1 *Games with heavy graphics*). |
| Yellow llama.cpp warnings when the model loads: `control-looking token … probably a bug in the model`, `'</s>' is a normal token here` | Normal for Gemma 4 files; nothing is wrong with the download. |
| `OnWorldBeginPlay: no ULineageAIWorldDataAsset bound yet …` at every Play | Normal: the world data asset is bound a moment later, when the world is created or loaded. |
| Slow replies in Hybrid or Cpu placement | Call **Prepare Conversation** when the chat opens. Close other programs that use VRAM, so more layers fit on the GPU. For CPU-only players, set a **Light Chat Model**. |
| NPCs answer in English although the player writes another language | The prompts are in English, so NPCs mostly answer in English. Support for other dialogue languages is planned after 1.0. |
| An NPC invents facts | Check that the fact is really in a description, memory or knowledge entry. `LineageAI.Memory.LogRecall 1` logs what the NPC looked up for each line, and `LineageAI.LLM.LogPrompts 1` logs the full prompts. |
| An NPC tells a secret too early | Make the memory **Secret** with a **Reveal Flag**; *Private* memories are shared when asked about directly. |
| Different results every run | Set **World Seed** in the simulation defaults. `LineageAI.LLM.Seed <n>` fixes the model's sampling for testing. |
| `LineageAI.LLM.ResetCache` | Clears the model's prompt cache if replies look stuck on an old conversation. |
| Memory search is unavailable (log: `[Embedding] Model not found`) | Download EmbeddingGemma (§1). Without it NPCs still talk, but they find memories by words only. |

### Getting help
If your problem is not listed, open an issue at https://github.com/TychoPilot/LineageAI-Docs/issues with the Output Log (`Saved/Logs/<Project>.log`), the model file name and your GPU. The newest version of this guide is at https://github.com/TychoPilot/LineageAI-Docs.
