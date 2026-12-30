# Sign in to FormCargo

This plugin adds FormCargo's MCP server. The server may still be starting, and
some agents load tools only when asked, so check it once more first. Then tell
the person how to sign in for their agent:

- **Claude Code:** type `/mcp`, choose **formcargo** and **Authenticate**, or
  run `claude mcp login plugin:formcargo:formcargo` in a terminal.
- **Codex:** run `codex mcp login formcargo` in a terminal, then start a new
  session. Installing the plugin from the terminal doesn't start sign-in.
- **Gemini CLI:** type `/mcp auth formcargo`.
- **Antigravity:** in `agy`, type `/plugin`, open **formcargo** and choose
  **Sign in**. In the app: Plugins → Installed → FormCargo → Accounts →
  **Sign in**. Then paste the code the page shows back there, not in the chat.

A FormCargo page opens: they sign in or sign up there (free, no card), pick a
workspace and choose **Allow full access** (or turn some permissions off).
Never ask for a password, code or token in chat. Some agents need a restart to
load new tools. Once the tools appear, call `list_forms` to confirm.
