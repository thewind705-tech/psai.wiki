# Coding agent

`psai /code` starts an agent that works on the files of your project.

```powershell
cd C:\path\to\your\project
psai /code
```

Then describe a task at the `code>` prompt, or give it right away:

```powershell
psai /code add a --verbose flag to main.py
```

It won't start at the top of a drive (like `C:\`); use it inside a project folder.

## What it can do

The agent has six tools:

| Tool | What it does | Asks first? |
|---|---|---|
| `list_files` | sees the folders and files | no |
| `read_file` | reads a file | no |
| `search` | searches the text of all files | no |
| `write_file` | creates or replaces a file | **yes** |
| `edit_file` | changes part of a file | **yes** |
| `run_command` | runs a PowerShell command | **yes** |

## Approving changes

Before every file change psai shows a diff (red lines removed, green lines added). Before every command it shows the command. Then it asks:

- `y`: yes
- `n`: no, and you can tell it what to do instead
- `a`: yes to all file edits for the rest of this task (commands still ask)
- `s`: stop the task

## Safety

- It can only touch files inside the folder you started it in.
- Commands run in a separate PowerShell process in that folder, with a 120 second time limit (`CommandTimeoutSec`). Press **Esc** to stop one.
- Edits keep each file's encoding and line endings.

## Tips for small local models

- Give **one small, clear task** at a time.
- **Name the files** when you can ("in src/app.js").
- If it gets confused, answer `n` and say exactly what you want, or type `/clear` and rephrase.
- Put facts about your project in `code.md` (see [[Custom prompts]]), for example "This project uses Python 3.12 and pytest".
- After 30 steps on one task (`MaxAgentSteps`) it asks whether to keep going.

## Commands inside /code

Same as [[Chat]]: `/save`, `/clear`, `/model`, `/help`, `/exit`, and `Esc`.

See also [[Using psai in VS Code]] for diffs in the editor.
