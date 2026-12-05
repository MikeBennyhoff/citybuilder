# CityBuilder

A city-building and war game for Windows. Play it yourself, play against a strategy file someone else wrote, or hand it to an AI.

**[Download the latest release](https://github.com/MikeBennyhoff/citybuilder/releases/latest)**

- Zone land, collect taxes, grow your city and fight your rivals for it.
- Write a **strategy file** (a few lines of text) and the computer player follows it. No AI needed. Play against it, or set two files against each other.
- After a match, get a folder with the numbers and a report page, ready to review (for example with an AI).
- Let any AI play: over MCP, over JSON lines, or with your own bot.
- Write a "playbook" in plain Markdown, run it, and replay every move with the AI's stated reason.

## Run it

1. Download `CityBuilder-0.2.1-win-x64.zip` and unzip it.
2. Run `CityBuilder.Game.exe`. Nothing to install.
3. To play against a strategy file or write one, read `docs\STRATEGY.md`. Scores: [the leaderboard](https://bps-corp.com/Free/CityBuilderBoard).
4. To let an AI play, read `docs\README-AI.md` in the unzipped folder.

Windows 64-bit. The programs are signed by Bennyhoff Products And Services LLC. Windows may still warn about a new download.

## Learn data analysis with your game

The game keeps its history in a file you can analyze. Free course, six short lessons, no sign-in: [Play a city, then analyze it](https://bps-corp.com/Training/CityBuilder).

## Good to know

- This is an early version (0.2.1), tried on one Windows 11 PC.
- Saves and game history are kept in `%LOCALAPPDATA%\CityBuilder`. Set `CITYBUILDER_HOME` to use another folder.
- The AI features need a model you provide: your own API key (which may cost money) or a local server such as Ollama.
- A bot you run is an ordinary program on your computer. Run only bots you trust.
- The F2 "Canvas" report pages are not part of this download.

## Terms

Free to download and use, and you may share the unchanged zip. Provided as is, with no warranty. The source code is not published.
Components from others are listed, with their licenses, in `THIRD-PARTY-NOTICES.txt` inside the zip.
