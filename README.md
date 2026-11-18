# Lanthyrn for Claude Code

[Lanthyrn](https://lanthyrn.com) makes narrated demo videos of web apps on your Mac. This plugin
lets Claude Code make them for you: it plans the video, rehearses it on your site, records it,
writes and speaks the narration, and has the video reviewed and fixed.

## Add it

You need Lanthyrn 0.15 or later, opened once, with Settings › Agents turned on. Then, in a
terminal:

```
claude plugin marketplace add builtbyberry/lanthyrn-claude-plugin
claude plugin install lanthyrn@lanthyrn
```

Restart Claude Code, then ask it for a video: "Make a demo video of the new invite flow."

If you added Lanthyrn before with `claude mcp add`, remove that one so Claude Code doesn't see
every tool twice: `claude mcp remove lanthyrn`.

## What it costs

Planning, rehearsing, recording, and narrating with a Mac voice are free. Anything that costs
money (Claude writing the lines, a review, a fix, an ElevenLabs voice) is asked in Lanthyrn's
window, and only you answer it, unless you let Claude make that project on its own and it fits
the project's monthly allowance, both set in the project's panel.

## What's in it

- The Lanthyrn MCP server, started from the Lanthyrn app wherever it's installed.
- The `make-a-demo-video` skill, which teaches Claude Code how to make a good video with it.

This repository is published from Lanthyrn's releases; changes are made there.
