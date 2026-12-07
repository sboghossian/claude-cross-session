# claude-cross-session

A Claude Code skill that tells Claude how its sessions and Projects can reach each other, and
where they can't.

Out of the box, two Claude Code sessions don't know the other exists, and two claude.ai Projects
never talk. Once you start splitting work across sessions ("this one does the API, that one does
the UI"), Claude needs to know which tool hands work to which place, and what happens to a
message after it leaves. This skill is that map.

## What it covers

- Which sessions and Projects can see each other, and the tool for each route
  (`ListAgents`, `SendMessage`, `start_session`, `/send-to-project`)
- A six-step hand-off: write the task down, send a pointer, get one idle notice, check the result
- Rules that stop the usual failures: asking a peer to do what your session was refused, reading
  silence as agreement, two sessions editing the same files
- The gaps: no Project-to-Project channel, no shared queue, memory kept per folder

## Install

```bash
git clone https://github.com/sboghossian/claude-cross-session.git
cp -R claude-cross-session/skills/cross-session ~/.claude/skills/
```

Start a new Claude Code session. The skill loads when you ask things like "send this to the other
session" or "do my sessions know about each other?", or when you type `/cross-session`.

## How sure is this?

The table comes from the tool descriptions in the Claude Desktop app (Code tab) in December 2026.
I checked one thing by hand: the reachable-peer list from `ListAgents`. The rest is what the tools
say about themselves, so re-check it when the app updates. If a tool in the skill is missing from
your session, your session is right and this file is out of date.

## License

MIT
