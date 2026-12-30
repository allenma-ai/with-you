# With You 2026

**English** · [繁體中文](README.zh-Hant.md) · [简体中文](README.zh-Hans.md) · [日本語](README.ja.md)

Look back on the year you spent working with your AI. It plays as a small paper theatre on a web page: you turn the cards over and leave with one image to share.

![Four cards from a made-up user's year](demo/en.jpg)

*Demo. Robin doesn't exist, and neither do the numbers.*

## How it goes

1. Say **"Do my year in review."** That's all you type. Your AI reads the records it can see, tells you little things it finds along the way, and hands you a web page.
2. Turn over the seven cards on the page, one at a time or all at once.
3. Save the one image made for sharing. The seven cards are private, just for you, and have no save button. The poster is simple: your name, a title, three plain numbers and one line, with no projects, dates or stories.
4. Want a card dropped or a line changed? Say so, and you get a new page.

The lantern is your AI. It wears that AI's colour and holds its sign, and the letter, the poster and the foot of the page say which one it was: Claude, ChatGPT, Gemini, Copilot, Grok, Perplexity, DeepSeek, Kimi, Qwen, Doubao or Mistral. Any other AI gets a star and its own name.

The cards cover your year in numbers, the longest project, your hours, the hardest win, three working habits, your title of the year, and a letter to next year's you, with a new-year wish. A card without enough data is skipped.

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
- The page runs on your device and is set to block outgoing data. It never connects to anything.
- Your AI provider sees what it always sees when you chat. This changes nothing there.
- Health, money, relationships, other people's private matters and client work stay off the cards unless you ask for them.
- The HTML file contains your private cards. **Share the poster image, not the HTML.**

## Credits

All the artwork is original and drawn by the code in this repository. The AI signs are our own little drawings, not the companies' logos. The page uses the fonts already on your device. The demo images use PingFang for Chinese, and LXGW WenKai and Klee One for English and Japanese; the last two are SIL Open Font License, not included here.

## Good to know

- This is an independent project. It isn't made, sponsored or endorsed by Anthropic, OpenAI, Google or anyone else named here; the names belong to their owners and only say what it works with.
- AI can get things wrong. Read your cards before you post them, and leave out anything you've agreed to keep confidential.
- The code is under the [MIT License](LICENSE) and comes as is, without warranty.
- With You and its author accept no liability for any loss arising from using it or from sharing what it makes.
