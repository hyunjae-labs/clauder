# clauder

**Six plugins that take over the chores around Claude Code.** Each one does a single job and can be installed on its own.

[한국어 README](README.ko.md)

![Your Claude Code in the middle: nod links it to your phone, tendr to other sessions, peer to Gemini, scribe to notes, lore to past conversations, kakaotalk to KakaoTalk on the Mac](docs/how-en.png)

| Plugin | What it does for you | How it works | Runs on |
|---|---|---|---|
| [**nod**](https://github.com/hyunjae-labs/nod) | When Claude is stuck at a login, a one-time code or a CAPTCHA, it hands that browser tab to your phone with a link. You do the one step and it carries on. | Chrome extension + CDP for picture and input; AES-GCM between phone and computer | macOS, Windows, Linux |
| [**tendr**](https://github.com/hyunjae-labs/tendr) | Opens your other Claude Code sessions, restarts them onto a new version in the same conversation, restores them after a reboot. | finds sessions from process data, checks that they are idle, then `SIGTERM` and `claude --resume` | macOS, Linux |
| [**peer**](https://github.com/hyunjae-labs/peer) | Hands work to Gemini; Claude answers its permission requests and questions, and when Gemini stalls, peer starts it again once before it tells Claude. | talks to the Antigravity CLI over ACP (JSON-RPC) | macOS, Linux |
| [**scribe**](https://github.com/hyunjae-labs/scribe) | Picks what a session learned, writes it into memory and notes, and corrects records that turned out wrong. | hooks start `claude -p`; Python checks every quote and does the writing | macOS, Windows, Linux |
| [**lore**](https://github.com/hyunjae-labs/lore) | Searches what you discussed with Claude Code, Codex and Antigravity, on your own computer. | MCP server; vector search (sqlite-vec) and BM25 (FTS5) merged with RRF | Anywhere with Node.js 20+ (checked on macOS) |
| [**kakaotalk**](https://github.com/hyunjae-labs/kakaotalk) | Finds messages, photos and files in KakaoTalk on your Mac, and sends messages. If you want, it keeps them before they are gone. Not made by Kakao. | reads a copy of the chats stored on the Mac; works KakaoTalk's window only to send | macOS 13 or later |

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
/plugin install kakaotalk@clauder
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

All six are free and open source (MIT).
