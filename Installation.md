# Installation

## What you need

- Windows with PowerShell 5.1 (already installed) or PowerShell 7
- [Ollama](https://ollama.com) or [LM Studio](https://lmstudio.ai), with at least one model downloaded (see [[Choosing a model]])

## Install

1. Download the latest `psai.zip` from the [Releases](https://github.com/thewind705-tech/psai/releases) page, or click **Code > Download ZIP** on the main repo page.
2. Right-click the zip, choose **Extract All**, then **Extract**.
3. Open the extracted folder that contains `install.ps1`. Click the File Explorer address bar, type `powershell` and press Enter.
4. Run:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install.ps1
   ```
5. Open a **new** PowerShell window and type `psai`.

The installer copies psai into your PowerShell modules folders (for both 5.1 and 7) and unblocks the files.

### "PowerShell is set to block scripts"

Windows blocks all scripts by default. The installer offers to switch your user account to `RemoteSigned`: scripts on your computer can run, scripts downloaded from the internet must be unblocked first. Answer `Y`.

If it fails, run this in a normal PowerShell window:
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```
If `Get-ExecutionPolicy -List` shows something under `MachinePolicy` or `UserPolicy`, your organization controls this setting and you'll need your IT team.

## First run

The first time you run `psai`, it asks:

1. **Ollama or LM Studio?**
2. **The server URL.** Press Enter for the default: `http://localhost:11434` for Ollama, `http://localhost:1234` for LM Studio.
3. **Which model** to use, from the ones you've downloaded.
4. **(Ollama only)** Whether to check that the model fits in your GPU memory. If it doesn't, psai offers to lower the context size until it does.
5. **(LM Studio only)** The context length you load the model with.

Your answers are saved in `%USERPROFILE%\.psai\config.json`. Run `psai /setup` to change them.

## Updating

Close your PowerShell windows, download the new zip, and run `install.ps1` again. Your settings, prompts and saved chats are kept. Check the version with `psai /version`.

## Uninstalling

```powershell
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1
```
It asks whether to delete your settings and saved chats too.
