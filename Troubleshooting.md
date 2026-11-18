# Troubleshooting

## "psai is not recognized"

Open a **new** PowerShell window after installing. If it still isn't found, run `Import-Module psai` and read the error it shows.

## "running scripts is disabled on this system"

Run:
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```
or run the installer again. See [[Installation]].

## The installer says "Security error" (or "Güvenlik hatası")

Usually harmless: the setting was saved, but PowerShell warns because the installer itself runs with `-ExecutionPolicy Bypass`. Check with `Get-ExecutionPolicy -List`: if `CurrentUser` is `RemoteSigned`, it worked.

## "Can't connect to http://localhost:11434"

Ollama isn't running. Start it from the Start menu or run `ollama serve`. For LM Studio, open the **Developer** tab and switch the server on. `psai /status` checks the connection.

## Answers are slow

Part of the model is probably running on the CPU. Run `psai /status` or `ollama ps`: it should say `100% GPU`. If not, lower `ContextLength` with `psai /config` (for example 16384 to 8192), or use a smaller model. See [[Choosing a model]]. The first answer after a while is also slower because the model has to load.

## Answers are too short

Add an instruction like "Give complete, detailed answers" to `chat.md`. See [[Custom prompts]].

## "does not support tools"

The model has no built-in tool calling. psai switches to describing the tools as text automatically. For better results in `/code`, use a model with tool support such as `qwen3.5:9b`.

## "The settings file is not valid JSON"

Something in `config.json` was edited wrongly. Open it with `psai /config` and check quotes and commas, or run `psai /setup` to recreate it.

## Old version still running after an update

Close every PowerShell window that used psai and open a new one. Check with `psai /version`.

## Reporting a problem

Open an [issue](https://github.com/thewind705-tech/psai/issues) and include the command you ran, the full error message, the output of `psai /version`, and whether you use Ollama or LM Studio.
