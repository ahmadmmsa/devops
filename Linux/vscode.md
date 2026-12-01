# VS Code

Editor tweaks I set up on every machine.

## Wrap selection in a bash block (multi-command)
Select text, press `Shift+/`, and it becomes a fenced ```` ```bash ```` block.

1. Install the **multi-command** extension.
2. Command Palette → `> Open User Settings (JSON)`, add:
```json
{
    "multiCommand.commands": [
    {
        "command": "multiCommand.wrapBashBlock",
        "sequence": [
        "editor.action.clipboardCopyAction",
        {
            "command": "editor.action.insertSnippet",
            "args": {
            "snippet": "```bash\n${CLIPBOARD}\n```"
            }
        }
        ]
    }
    ]
}
```
3. Command Palette → `> Open Keyboard Shortcuts (JSON)`, add:
```json
[
    {
        "key": "shift+/",
        "command": "multiCommand.wrapBashBlock",
        "when": "editorHasSelection"
    }
]
```
> The binding only fires while text is selected (`editorHasSelection`), so a normal `?` still types.
