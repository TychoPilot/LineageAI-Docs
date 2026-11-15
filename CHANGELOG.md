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
- **Conversations:** free-text dialogue with any NPC through a local language model (llama.cpp, tuned for Gemma 4):
  - streaming replies;
  - a persona read ahead while the player types (Prepare Conversation);
  - long conversations condensed in the background.
- **Memory:**
  - conversations are stored as first-person memories;
  - NPCs recall people, days, places and topics (by meaning with EmbeddingGemma) and answer from what they found;
  - NPCs forget the player over time unless they talked often.
- **Secrets and quest knowledge:**
  - shareable, private and secret memories;
  - knowledge assets with audiences, unlock conditions and world flags.
- **Places:** location markers, directions with distances and landmarks, and a behaviour tree task that lets the model choose where an NPC goes.
- **Hardware:**
  - CUDA, Vulkan and CPU backends;
  - automatic GPU layer fitting;
  - an optional light model for weaker machines.
- **Blueprint API:**
  - subsystems for population, memory, model, saves and locations;
  - "And Wait" nodes for starting, loading, saving, time skips and generated events;
  - tooltips on every node and setting.
- **Example:** a playable village with:
  - a start screen, world creation, loading screens and options (graphics settings, AI on GPU or CPU);
  - day and night from the simulation clock, with lamps at night;
  - NPCs with a behaviour tree;
  - a chat window and a database browser.
