# Using psai in VS Code

1. Open your project: **File > Open Folder**.
2. Open the terminal with `` Ctrl+` `` (or **Terminal > New Terminal**). Make sure it's **PowerShell** (the name shows at the top right of the terminal panel).
3. Run:
   ```powershell
   psai /code
   ```
   It should say *"Proposed changes also open as diffs in VS Code."*

Now, when the agent wants to change a file:

- a **diff tab** opens in the editor: left is the file now, right is the proposed version,
- you **approve in the terminal** (`y`, `n`, `a` or `s`),
- after you approve, the file opens at the changed line.

Tip: move the terminal to the side (right-click its tab > **Move Panel Right**) so you can see the diff and the terminal together.

## If no diff tabs open

Run `Get-Command code` in the terminal. If it's not found, reinstall VS Code with **"Add to PATH"** ticked and restart VS Code.

For VS Code Insiders, Cursor or VSCodium, set `EditorCommand` to `code-insiders`, `cursor` or `codium` (see [[Settings]]). To always use the terminal instead, set `DiffViewer` to `terminal`.

## Using the same model in VS Code's own AI features

Ollama can serve psai and VS Code at the same time. Point an extension that supports Ollama (for example Continue or Cline) at `http://localhost:11434` and choose the same model.
