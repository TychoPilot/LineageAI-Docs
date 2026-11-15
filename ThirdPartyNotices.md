# Third-Party Notices

LineageAI includes or loads the following third-party software. Each one stays under its own license. The license texts are reproduced or linked below.

## Included with the plugin

### llama.cpp and ggml
- **Files:** `Source/ThirdParty/LlamaCpp/Include/*.h`, and in `Source/ThirdParty/LlamaCpp/Bin/`: `llama.dll`, `llama-common.dll`, `ggml*.dll`.
- **Source:** https://github.com/ggml-org/llama.cpp (Windows x64 build of July 2026).
- **License:** MIT, also in `Source/ThirdParty/LlamaCpp/LICENSE_llama_cpp.txt`.

```
MIT License

Copyright (c) 2023-2026 The ggml authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### SQLite
- **Files:** `Source/ThirdParty/sqlite/include/sqlite3.h`, `Source/ThirdParty/sqlite/lib/Win64/sqlite3.dll` and `sqlite3.lib`.
- **Source:** https://sqlite.org
- **License:** public domain (https://sqlite.org/copyright.html), also in `Source/ThirdParty/sqlite/LICENSE_sqlite.txt`.

### NVIDIA CUDA runtime libraries
- **Files:** `cudart64_12.dll`, `cublas64_12.dll` and `cublasLt64_12.dll` (CUDA Toolkit 12.4) in `Source/ThirdParty/LlamaCpp/Bin/`.
- **Purpose:** used by the CUDA backend (`ggml-cuda.dll`) on NVIDIA GPUs.
- **License:** redistributed under the NVIDIA CUDA Toolkit End User License Agreement, which lists these files as redistributable (https://docs.nvidia.com/cuda/eula/). See `Source/ThirdParty/LlamaCpp/NOTICE_NVIDIA_CUDA.txt`.

### Microsoft LLVM OpenMP runtime
- **File:** `libomp140.x86_64.dll` in `Source/ThirdParty/LlamaCpp/Bin/`.
- **Purpose:** used by the CPU backend.
- **License:** redistributable code of Microsoft Visual Studio, under the Visual Studio license terms (https://learn.microsoft.com/visualstudio/releases/2022/redistribution). See `Source/ThirdParty/LlamaCpp/NOTICE_LLVM_OpenMP.txt`.

## Not included: the language models

The plugin needs model files in GGUF format, and you download them yourself (see the User Guide, Installation):

| Model | File | Download page | License |
|---|---|---|---|
| Gemma 4 12B instruct (dialogue) | `gemma-4-12b-it-IQ4_XS.gguf` | https://huggingface.co/unsloth/gemma-4-12b-it-GGUF | Apache License 2.0 (https://ai.google.dev/gemma/docs/gemma_4_license) |
| Gemma 4 E4B instruct (optional light model) | `gemma-4-E4B-it-Q4_0.gguf` | https://huggingface.co/unsloth/gemma-4-E4B-it-GGUF | Apache License 2.0 |
| EmbeddingGemma 300M (finding memories by meaning) | `embeddinggemma-300M-Q8_0.gguf` | https://huggingface.co/ggml-org/embeddinggemma-300M-GGUF | Gemma Terms of Use (https://ai.google.dev/gemma/terms) and Gemma Prohibited Use Policy (https://ai.google.dev/gemma/prohibited_use_policy) |

If you ship a game with these models, you must follow their licenses:
- **Gemma 4 (Apache 2.0):** include the license text with the game.
- **EmbeddingGemma (Gemma Terms of Use):** pass the use restrictions on to your players, and include the notice "Gemma is provided under and subject to the Gemma Terms of Use found at ai.google.dev/gemma/terms".

The plugin also works with other GGUF chat models that llama.cpp supports (Gemma 3, Llama 3, ChatML models). Each model has its own license.
