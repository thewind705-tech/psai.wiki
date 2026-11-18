# Custom prompts

You can give the model your own instructions with plain text files in `%USERPROFILE%\.psai` (the same folder as `config.json`). psai adds them to what it tells the model.

| File | Used for |
|---|---|
| `prompt.md` | every mode |
| `command.md` | one-shot commands (`psai "..."`) |
| `chat.md` | chat (`psai`) |
| `code.md` | the coding agent (`psai /code`) |
| `explain.md` | `psai /explain` |

## Editing

Open a file in Notepad from PowerShell. If it doesn't exist yet, Notepad asks whether to create it; click **Yes**.

```powershell
notepad "$HOME\.psai\prompt.md"
notepad "$HOME\.psai\chat.md"
notepad "$HOME\.psai\code.md"
```

Write one instruction per line, save with **Ctrl+S**, and close Notepad. The files are read each time psai starts, so there's nothing to reload. To remove your instructions, empty or delete the file.

## Examples

Longer chat answers (`chat.md`):
```
Give complete, detailed answers. Explain the why, not only the what, and include examples.
```

Language (`prompt.md`):
```
Reply in English by default. If I say "Türkçe konuş", switch to Turkish; if I say "speak English", switch back.
```

Project facts (`code.md`):
```
This project uses Python 3.12 and pytest. Run tests with: python -m pytest
Do not add new dependencies without asking.
```

Keep these files short: every line uses part of the model's context.

Ollama Modelfile `SYSTEM` prompts and LM Studio's system prompt box are **not** used: psai always sends its own system prompt, which replaces them.
