# Choosing a model

psai works with any chat model in Ollama or LM Studio. What matters most is how much memory your **graphics card (GPU)** has: the model and its context both need to fit in it, or part of the model runs on the CPU and everything gets several times slower.

## Recommended for 8 GB graphics cards

| Model | Size (Q4_K_M) | Good for |
|---|---|---|
| `qwen3.5:9b` | about 6.6 GB | everything, especially `/code` (reliable tool calling) |
| `qwen2.5-coder:7b` | about 4.7 GB | one-shot commands and chat; `/code` works but less reliably |

In Ollama:
```powershell
ollama pull qwen3.5:9b
```
In LM Studio, search for the model name and download a **Q4_K_M** file.

## Quantization

"Quantized" models are compressed to use less memory. **Q4_K_M** is the usual balance of size and quality. Larger files like Q8_0 are slightly better but need much more memory.

## Context length

The context is how much text the model can keep in mind at once: your messages, its answers, and files it reads in `/code`. More context uses more GPU memory.

| Context | Rough extra memory for a 7B model |
|---|---|
| 8192 | about 0.5 GB |
| 16384 | about 1 GB |
| 32768 | about 2 GB |

psai uses 16384 by default. Check that everything fits with `psai /status` or `ollama ps` (it should say `100% GPU`). If not, lower `ContextLength` with `psai /config`.

With **LM Studio**, the context length is set in LM Studio when the model loads. Put the same number in `ContextLength` so psai knows how much fits.

## Tool calling

The [[Coding agent]] needs models that support *tool calling*. Models without it still work: psai notices and describes the tools to the model as text instead, but results are less reliable.

Keep tasks small: a 7-9B model is good at "add X to this function", not at "refactor the whole app".
