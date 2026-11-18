# Commands

## From PowerShell

| Command | What it does |
|---|---|
| `psai "..."` | suggest a command, then run or copy it ([[One-shot commands]]) |
| `psai` | start a chat ([[Chat]]) |
| `psai /code [task]` | coding agent for the current folder ([[Coding agent]]) |
| `psai /explain` | explain the last error in this window |
| `psai /history` | list saved chats ([[Saved chats]]) |
| `psai /history open` | open the saved chats folder |
| `psai /resume [number]` | continue the newest saved chat, or number N |
| `psai /model` | pick another model |
| `psai /status` | show settings, check the server and GPU use |
| `psai /config` | open the settings file ([[Settings]]) |
| `psai /setup` | run the first-time setup again |
| `psai /version` | show the installed version |
| `psai /help` | list the commands |

## Inside chat and /code

| Command | What it does |
|---|---|
| `/save [name]` | save now, optionally with a name |
| `/clear` | start a new conversation (the old one stays saved) |
| `/model` | switch model |
| `/help` | list these commands |
| `/exit` | leave |
| `Esc` | stop the current reply or command |
| `"""` | start and end a multi-line message |

## Approvals in /code

| Key | Meaning |
|---|---|
| `y` | yes |
| `n` | no (you can say what to do instead) |
| `a` | yes to all file edits for this task |
| `s` | stop the task |
