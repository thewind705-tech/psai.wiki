# One-shot commands

Ask for something you want to do, and psai answers with a PowerShell command:

```powershell
psai "show my IP address"
psai "rename all .jpeg files here to .jpg"
psai "which process is using port 8080"
```

Then it asks:

- `y`: run the command now
- `c`: copy it to the clipboard
- `n`: do nothing

After you run or copy a command, it's also in your PowerShell history: press the **Up arrow** to edit it and run it again.

Commands that delete or change things (like `Remove-Item` or `Stop-Process`) get a **red warning** first. Read them before you run them.

## Always use quotes

Put your request in quotes. Without them PowerShell reads some characters itself: `|`, `>`, `;`, `$` and `(` have special meanings, and `1GB` turns into `1073741824`.

## Questions instead of tasks

If you ask a question ("what is a PowerShell module?"), psai answers in a few sentences without a command.

## Explaining errors

When a command fails with a red error, run:
```powershell
psai /explain
```
psai explains the last error in that window and, if it can, suggests a fixed command you can run or copy.
