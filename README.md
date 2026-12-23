# clauder

**Five plugins that take over the chores around Claude Code.** Each one does a single job and can be installed on its own.

[한국어 README](README.ko.md)

![Your Claude Code in the middle: nod links it to your phone, tendr to other sessions, peer to Gemini, scribe to notes, lore to past conversations](docs/how-en.png)

| Plugin | What it does for you | Runs on |
|---|---|---|
| [**nod**](https://github.com/hyunjae-labs/nod) | Claude is stuck at a login, a one-time code or a CAPTCHA while you are out. It sends you a link, you do that one step on your phone, and it carries on. | macOS, Windows, Linux |
| [**tendr**](https://github.com/hyunjae-labs/tendr) | Claude looks after your other Claude Code sessions: opens them, restarts them onto a new version in the same conversation, brings back dropped Remote Control links. | macOS, Linux |
| [**peer**](https://github.com/hyunjae-labs/peer) | Claude hands work to Gemini and always knows what it is doing: each step, each question, and when it is stuck. | macOS, Linux |
| [**scribe**](https://github.com/hyunjae-labs/scribe) | What a session learned is written down where the next one will find it, and wrong records are corrected. | macOS, Windows, Linux |
| [**lore**](https://github.com/hyunjae-labs/lore) | Search everything you ever discussed with Claude Code, Codex or Antigravity, by meaning and by word, on your own computer. | Anywhere with Node.js 20+ (checked on macOS) |

## Install

In Claude Code, add the collection once:

```
/plugin marketplace add hyunjae-labs/clauder
```

Then install what you want:

```
/plugin install nod@clauder
/plugin install tendr@clauder
/plugin install peer@clauder
/plugin install scribe@clauder
/plugin install lore@clauder
```

Finish with `/reload-plugins`. You can also just tell Claude: "Add the hyunjae-labs/clauder marketplace and install nod."

What each one needs, and how to use it, is in its own README, linked in the table.

## Which one first?

- You work from your phone, or leave Claude running while you are out: **nod**, then **tendr**.
- Claude keeps making the same mistake, or you keep explaining the same thing: **scribe**.
- "We talked about this last month, where was it?": **lore**.
- You want a second opinion from another model: **peer**.

scribe and lore go together: scribe keeps the short rules, lore finds the whole conversation behind them.

## Update and remove

```
/plugin marketplace update clauder
/plugin update nod@clauder
/plugin uninstall nod@clauder
```

All five are free and open source (MIT).
