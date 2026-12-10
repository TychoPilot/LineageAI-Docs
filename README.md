# LineageAI

**[Get LineageAI on Fab](https://www.fab.com/listings/1d0252ad-80b2-44d9-96cd-fddc7c53bea5)**

LineageAI gives an Unreal Engine game a village of NPCs with families, a shared history, a daily life and an inner voice.
- **Generated families:** every NPC is generated with parents, a spouse, children, traits and a life story.
- **Lives that go on:** NPCs age on their birthdays, marry, have children and die while the game runs.
- **Free conversation:** the player can talk with any of them in free text, and they remember those conversations.

The dialogue runs on a local language model through **llama.cpp**, embedded in the plugin. You need no server, no internet connection and no per-token cost. It runs **Gemma 4** models (E2B, E4B, 12B and their fine-tunes as GGUF); its prompts are made for them.

## What NPCs can do

- **Talk in character.** Each NPC knows:
  - its own name, age, occupation and traits;
  - its family and the world it lives in;
  - the real places of your level;
  - what it did today and yesterday.
- **Remember.** Conversations are saved as memories, and day digests and life events stay as well.
  - **What is kept:** conversations become first-person memories; daily events become day digests at midnight; life events stay for good.
  - **How NPCs look things up:** by person ("your sister's husband"), by time ("last week") or by meaning (EmbeddingGemma). They then answer from what they found instead of making it up.
  - **Forgetting:** NPCs forget a stranger they met once, but remember a friend for years.
- **Keep secrets.** Memories can be shareable, private or secret.
  - A secret is only revealed once a world flag allows it.
  - Quest knowledge is only given to the NPCs who should have it.
  - When a locked topic comes up, the NPC steers away from it naturally.
- **Give directions.** NPCs know the places listed in the world data asset. They measure the distance from where they stand with your level's location markers, and they don't invent roads or landmarks.
- **Live their lives.** At every in-game midnight the simulation rolls deaths, marriages and births from yearly rates. Each one happens at its own minute of the day, the families hear about it, and Blueprint events let your game react.
- **Choose where to go.** A behaviour tree task asks the model where an NPC goes next, based on its character, the time of day and where it has recently been.

## Requirements

- Unreal Engine 5.8, Windows 64-bit.
- A GPU with about 8 GB of free VRAM for Gemma 4 12B. NVIDIA cards use CUDA and other cards use Vulkan. A light model for smaller GPUs and a CPU fallback are supported.
- About 7 GB of disk space for the models, which you download yourself (see Quick start).
- Visual Studio 2022 to package a game (the plugin contains C++ code).

## Quick start

Start here: these steps get the example running in about 25 minutes, plus the model download. Then the Tutorial builds your own village.

1. **Create or open a project.** Blueprint and C++ projects both work; the Tutorial uses **Create project → Games → Third Person → Blueprint**.
2. **Install** LineageAI from [Fab](https://www.fab.com/listings/1d0252ad-80b2-44d9-96cd-fddc7c53bea5) into your project (Epic Games Launcher → Fab library → **Install Plugin** → choose the project → **Install**), then open the project. **Edit → Plugins** shows LineageAI ticked.
3. **Download the models.** On each page, open **Files and versions** and click the download arrow next to exactly this file name (not the page's *Use this model* button, which suggests other files):
   - `gemma-4-12b-it-IQ4_XS.gguf` from [unsloth/gemma-4-12b-it-GGUF](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF) (dialogue, 6.4 GB: 6,375,734,080 bytes);
   - `embeddinggemma-300M-Q8_0.gguf` from [ggml-org/embeddinggemma-300M-GGUF](https://huggingface.co/ggml-org/embeddinggemma-300M-GGUF) (finding memories, 334 MB);
   - optional, for weaker machines: `gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf` from [unsloth/gemma-4-E4B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-E4B-it-qat-GGUF) (4.2 GB).

   Create the folders `Saved/LineageAI/Models` inside your project folder (next to the `.uproject` file) and put the files there. A download that stopped early leaves a smaller file: compare the size.
4. **Set the model:** in **Edit → Project Settings → Plugins → LineageAI Settings → Model**, set **Chat Model** to `gemma-4-12b-it-IQ4_XS.gguf` (the file name; no path needed).
5. **Play the example:** in the Content Browser, click **Settings** (the gear at the top right) and tick **Show Plugin Content**. Then open **Plugins → LineageAI → Example → Maps → L_LineageExample** and press **Play**. Choose **New world → Village → Create world**, walk up to someone and press **E** to talk.
6. **Build your own world:** the [Tutorial](Tutorial.md) builds a living village in your own project, step by step:
   - a **LineageAI World Data Asset** with your places and name and trait tables;
   - **Lineage Location Actors** in your level;
   - NPCs with a **LineageAI Character Component** and a behaviour tree;
   - a game mode that starts the model and the world (**Start Backend**, **Start New Simulation And Wait**);
   - a chat window (**Request Chat with Character**).

## Documentation

| Document | What it is for |
|---|---|
| [Tutorial](Tutorial.md) | Step by step from an empty level to NPCs who walk, talk and remember, with a picture of every Blueprint. Do it after the Quick start. |
| [User Guide](UserGuide.md) | How each system works: installation, the example, the world data asset, saves, conversations, memories and secrets, places, the calendar, daily life, shipping, troubleshooting. |
| [API Reference](ApiReference.md) | Every Blueprint node with its inputs and outputs; every event, struct, enum and setting. |
| [Example Reference](ExampleReference.md) | Every Blueprint, function, variable and comment of the example. |

Every node and setting also has a tooltip in the editor.

## Modules

| Module | Contents |
|---|---|
| `LineageAICore` | Character data, traits, the calendar, the world data asset, knowledge assets, settings. |
| `LineageAIDatabase` | SQLite saves: characters, memories, the memory archive, embeddings. |
| `LineageAILLM` | The embedded llama.cpp backend, conversations, recall and summaries. |
| `LineageAI` | Population and daily simulation, memory and recall, character component, behaviour tree tasks, the "And Wait" nodes. |
| `LineageAIUI` | A database browser widget for the population. |

## Support

Documentation: https://github.com/TychoPilot/LineageAI-Docs

Questions and bug reports: open an issue at https://github.com/TychoPilot/LineageAI-Docs/issues. Please include:
- the Output Log (`Saved/Logs/<Project>.log`);
- the model file name;
- your GPU.

## Licenses

LineageAI and its documentation are © 2026 Alan Osman, all rights reserved; the example's mannequin characters and animations are Epic Games content. You get the plugin through Fab, under the Fab End User License Agreement.

The plugin includes:
- llama.cpp and ggml, v1.1.0 (MIT);
- SQLite (public domain);
- the NVIDIA CUDA runtime libraries (CUDA EULA);
- the LLVM OpenMP runtime (Apache 2.0 with LLVM Exceptions).

The models are not included:
- Gemma 4 models are licensed under Apache 2.0.
- EmbeddingGemma is covered by the Gemma Terms of Use.

See [ThirdPartyNotices.md](ThirdPartyNotices.md) and the User Guide's section *Shipping a game*.
