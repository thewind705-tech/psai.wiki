# Saved chats

Every chat and `/code` session is saved automatically to `%USERPROFILE%\.psai\chats`, as:

- a `.json` file, used to resume the chat,
- a `.md` file, a readable transcript you can open in Notepad or VS Code.

The saved copy keeps the **whole** conversation, even the parts the model had to forget to fit its context.

## Commands

| Command | What it does |
|---|---|
| `psai /history` | lists saved chats, newest first, numbered |
| `psai /resume` | continues the newest one |
| `psai /resume 3` | continues number 3 from the list |
| `psai /history open` | opens the folder in File Explorer |
| `/save` | inside chat or `/code`: save now |
| `/save name` | save it with a name |

When you resume, psai shows your last question and answer so you know where you left off. Resuming a `/code` session switches to its project folder first.

## Keeping and deleting

- Named chats (`/save name`) are never deleted automatically.
- Unnamed chats are kept up to `MaxSavedChats` (100 by default); older ones are deleted.
- `/clear` starts a new chat; the old one stays saved.
- To turn automatic saving off, set `SaveChats` to `false`. `/save` still works.

A resumed chat only remembers as much as fits in the model's context. In a very long chat the oldest parts are left out of what the model sees, but they stay in the saved file.
