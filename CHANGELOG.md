# Changelog

## 1.0.0 (first release)

For Unreal Engine 5.8 on Windows 64-bit.

- **Population:**
  - generated founder families with decades of simulated history: births, marriages, deaths and inherited traits;
  - a soft population limit;
  - a world seed for reproducible villages.
- **Daily life:** a calendar with your own months and day length. At every midnight:
  - the day's events become day digests;
  - birthdays make characters older;
  - deaths, marriages and births happen at their own minute of the day;
  - Blueprint events let your game react.
- **Conversations:** free-text dialogue with any NPC through a local Gemma 4 model (llama.cpp):
  - streaming replies; a reply that starts over, or begins to write the model's own thoughts, is cut there;
  - a persona read ahead while the player types (Prepare Conversation);
  - the memory check and the memory lookup prepared while the player reads and types, beside the conversation in the model's cache, so every reply starts sooner, most of all on the CPU (when there is room for it in VRAM, or in RAM on the CPU);
  - long conversations condensed in the background into the NPC's notes, which keep the player's name and introduction and skip restated facts; the summary of a conversation the player just left pauses for their next lines.
- **Memory:**
  - conversations are stored as first-person memories;
  - NPCs recall people, days, places and topics (by meaning with EmbeddingGemma) and answer from what they found; in an old conversation, the sentences that match the player's line come first;
  - NPCs forget the player over time unless they talked often.
- **Secrets and quest knowledge:**
  - shareable, private and secret memories;
  - knowledge assets with audiences, unlock conditions and world flags.
- **Places:** location markers (also in streaming levels and World Partition cells), directions with distances and landmarks, and a behaviour tree task that lets the model choose where an NPC goes (from your data when the model is not entirely on the GPU, or when a choice waits longer than 10 s); NPCs say they don't know a place that does not exist, but don't deny the player's own places or what the player tells them; an NPC that stops at the edge of a crowded place counts as arrived.
- **Hardware:**
  - CUDA, Vulkan and CPU backends (llama.cpp v1.1.0);
  - automatic GPU layer fitting, by the weights that actually go to the GPU (the light model's embedding tables stay in system memory);
  - background work (NPC choices, summaries of past conversations) runs in small pieces with short pauses, and what the plugin reads ahead while the player types goes to the GPU in pieces, so the game's frames keep going; background work runs at full speed as soon as the player, a time skip or a save waits for it, and the log shows the game's frames for every model job;
  - an optional light model for weaker machines;
  - a dedicated GPU is preferred; a PC with only integrated graphics runs on the CPU, which is faster there.
- **Saves:** one SQLite file per world; a game closed during world creation leaves no half-made world behind, and a game that crashes while it writes keeps its last complete save.
- **Blueprint API:**
  - subsystems for population, memory, model, saves and locations;
  - model settings players can change and keep (Save Settings stores them in the player's GameUserSettings.ini);
  - "And Wait" nodes for starting, loading, saving, time skips and generated events;
  - tooltips on every node and setting.
- **Documentation:** a step-by-step tutorial (a living village in your own project), the User Guide, an API reference of every node, event, struct and setting, and a reference of the example's Blueprints.
- **Example:** a playable village with:
  - a start screen, world creation, loading screens and options (graphics, window mode and resolution, AI on GPU or CPU, back to the main menu);
  - day and night from the simulation clock, with lamps at night;
  - NPCs with a behaviour tree;
  - a chat window and a database browser.
