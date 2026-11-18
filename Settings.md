# Settings

`psai /config` opens `%USERPROFILE%\.psai\config.json`. Changes apply the next time you start psai.

| Setting | Default | What it does |
|---|---|---|
| `Provider` | | `ollama` or `lmstudio` |
| `Url` | | server address |
| `Model` | | model name (change it with `psai /model`) |
| `ApiKey` | `""` | only if your server needs one (sent as a Bearer token) |
| `ContextLength` | `16384` | context size in tokens. Ollama uses it directly; with LM Studio, match what LM Studio loads |
| `Temperature` | `null` | `null` uses the model's own default |
| `Think` | `null` | Ollama only: `false` turns thinking off for faster answers, `true` forces it |
| `ShowThinking` | `false` | show the model's thinking in gray instead of a spinner |
| `DiffViewer` | `"auto"` | `auto` (VS Code diffs when inside VS Code), `vscode`, or `terminal` |
| `EditorCommand` | `"code"` | the editor's command, e.g. `code-insiders` or `cursor` |
| `OpenEditedFiles` | `true` | open changed files in the editor after you approve them |
| `CommandTimeoutSec` | `120` | time limit for commands the agent runs |
| `RequestTimeoutSec` | `300` | how long to wait for the model before giving up |
| `MaxToolOutputChars` | `12000` | most text of a file or command output the agent sees at once |
| `MaxAgentSteps` | `30` | steps before the agent asks whether to keep going |
| `SaveChats` | `true` | save chats automatically |
| `MaxSavedChats` | `100` | how many unnamed saved chats to keep |

The file must stay valid JSON: keep the quotes around text, the commas between lines, and use `true`, `false` or `null` without quotes. If psai says the file isn't valid, fix it or run `psai /setup` to start over.

## Other files in the .psai folder

| Path | What it is |
|---|---|
| `prompt.md`, `chat.md`, `command.md`, `code.md`, `explain.md` | your [[Custom prompts]] |
| `chats\` | your [[Saved chats]] |
