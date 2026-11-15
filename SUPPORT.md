# Support

LineageAI is supported through this repository's [Issues](https://github.com/TychoPilot/LineageAI-Docs/issues).

## Before you open an issue
- Check **Troubleshooting** at the end of the [User Guide](UserGuide.md#13-troubleshooting).
- Make sure the model files are where the User Guide's section *Installation* says (`Saved/LineageAI/Models` by default), and that **Get Model State** reports Ready.

## What to include
- The LineageAI version (Edit → Plugins) and your Unreal Engine version (5.8).
- The Output Log: `Saved/Logs/<Project>.log`. The lines starting with `[LLM Runtime]` show the model file, the backend (CUDA, Vulkan or CPU) and the video memory.
- The model file name (for example `gemma-4-12b-it-IQ4_XS.gguf`).
- Your GPU and how much video memory it has.
- What you did, what you expected and what happened. For a Blueprint problem, a screenshot of the graph helps.

## Feature requests
Open an issue with the label *enhancement* and describe what your game needs.

Please don't post your Fab order number or personal data in an issue.
