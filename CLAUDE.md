# Claude Code in localled

@AGENTS.md

AGENTS.md, imported above, holds the rules for every agent. This file adds what Claude Code needs on top.

## Done means it works for the user

Green CI doesn't make a feature, a fix, or any code change done. Before you call it done, use it
the way its user will meet it, and read what they would see:

- Run `python server.py`, open http://127.0.0.1:3000 in a browser (use the Claude in Chrome extension),
  and click through the screen you changed: search, analysis, clustering, chat.
- Read the rendered page and the browser console, not only the server log.
- Put what you ran and what the user saw in the pull request body. If you couldn't try a change
  this way, say so and why.
