# With You 2026

**English** · [繁體中文](README.zh-Hant.md) · [简体中文](README.zh-Hans.md) · [日本語](README.ja.md)

Look back on the year you spent working with your AI. It plays as a small paper theatre: you guess, the card turns over, and you leave with images.

![Four cards from a made-up user's year](demo/en.jpg)

*Demo. Robin doesn't exist, and neither do the numbers.*

## How it goes

1. Say **"Do my year in review."** Your AI tells you which records it can see and asks what to leave out.
2. You guess three things: your longest project, your busiest month, and what you kept making it redo.
3. Seven cards turn over one at a time. You can drop a card or change a line.
4. You leave with a private set, a share set without project names or quotes, and one poster made for sharing.

The cards cover your year in numbers, the longest project, your hours, the hardest win, three working habits, your title of the year, and a letter to next year's you, with a new-year wish. The share version of the letter leaves out names and projects. A card without enough data is skipped.

## Use it

| Your AI | What to do |
|---|---|
| Claude (web, desktop, mobile) | Zip this folder and add it under Skills in settings. Turn on chat search so it can find your year. |
| Claude Code | Put this folder in `~/.claude/skills/`. |
| ChatGPT, Gemini, others | Attach `SKILL.md` to a new chat and say "Follow this file and do my year in review." If it can't see old chats, attach your data export too. |
| An AI that can't make files | Open `with-you.html`, and paste in the block of data it gives you. |

So far it has only been tried with Claude. It speaks your language; English, Traditional Chinese, Simplified Chinese and Japanese have been checked image by image.

## Your privacy

- The skill doesn't collect, send or upload anything, and it never asks for your email. There is no server.
- The page runs on your device and is set to block outgoing data. It connects to nothing by itself. If you press "Handwritten font", it fetches the font from Google Fonts or jsDelivr.
- Your AI provider sees what it always sees when you chat. This changes nothing there.
- Health, money, relationships, other people's private matters and client work stay off the cards unless you ask for them.
- The HTML file contains your private version. **Share the images, not the HTML.**

## Credits

All the artwork is original and drawn by the code in this repository. Fonts: LXGW WenKai and Klee One, both SIL Open Font License, not included here.

## Good to know

- This is an independent project. It isn't made, sponsored or endorsed by Anthropic, OpenAI, Google or anyone else named here; the names belong to their owners and only say what it works with.
- AI can get things wrong. Read your cards before you post them, and leave out anything you've agreed to keep confidential.
- The code is under the [MIT License](LICENSE) and comes as is, without warranty.
