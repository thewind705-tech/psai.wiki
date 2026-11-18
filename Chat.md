# Chat

Type `psai` with nothing after it to start a conversation:

```powershell
psai
```

Write your messages at the `you>` prompt. The conversation continues until you leave.

## Commands inside chat

| Command | What it does |
|---|---|
| `/save` | save the chat now |
| `/save name` | save it with a name |
| `/clear` | start a new conversation (the old one stays saved) |
| `/model` | switch to another model |
| `/help` | list these commands |
| `/exit` | leave |
| `Esc` | stop the reply that's coming in |

## Multi-line messages

Pasting several lines sends them as **one** message. You can also type `"""` on its own line, write as many lines as you like, then type `"""` again to send.

## Thinking models

Some models "think" before answering. While they do, psai shows a spinner. To see the thinking in gray instead, set `ShowThinking` to `true` (see [[Settings]]). With Ollama, `Think: false` turns thinking off for faster answers.

## Long chats

The model can only keep a limited amount of text in mind (its context). In long chats psai leaves the oldest messages out of what it sends, and shows a short note when it does. Your saved copy keeps everything; see [[Saved chats]].

To change how the chat answers (longer replies, a language, a style), see [[Custom prompts]].
