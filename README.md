# GitBot

A lightweight Discord bot and local companion daemon for GitHub. Back up local folders to GitHub, get notified about new commits and releases, and keep local clones up to date, all from Discord slash commands.

Built with Node.js and TypeScript, using Discord Components V2 for its messages.

## Features

- **`/github sync`**: push a local folder to a GitHub repository. It initializes git, commits and pushes for you.
- **`/github track`**: watch repositories and post new commits and releases to a channel.
- **`/github autoget`**: pull the latest changes from a repository into a local folder on a schedule.
- Runs silently in the background on Windows, with autostart on Windows, Linux (systemd) and macOS (LaunchAgents).
- Optional Cloudflare Worker keep-alive pinger.

## Requirements

- Node.js 18+
- Git on your `PATH`
- A Discord bot token and application ID ([Developer Portal](https://discord.com/developers/applications))
- A GitHub personal access token with repo access

## Setup

```bash
git clone https://github.com/NotRainYuu/gitbot.git
cd gitbot
npm install
cp .env.example .env
```

Fill in `.env`:

```env
DISCORD_TOKEN=your_discord_bot_token
CLIENT_ID=your_application_id
GUILD_ID=
GITHUB_TOKEN=ghp_your_token
PREFIX=.sync
TRACK_INTERVAL_MINUTES=30
AUTOGET_INTERVAL_MINUTES=5
CF_WORKER_URL=
CF_WORKER_PING_INTERVAL_SECONDS=120
CF_WORKER_AUTO_WAKEUP=true
```

Leave `GUILD_ID` empty to register commands globally, or set it to register them instantly in one server.

Register the slash commands once:

```bash
npm run deploy-commands
```

On Windows you can also run `startme.bat` for a guided setup.

## Running

| Command | What it does |
| :--- | :--- |
| `npm start` | Run in the foreground |
| `npm run dev` | Run with auto reload while developing |
| `npm run build` | Compile TypeScript to JavaScript |
| `npm run start:silent` | Run in the background on Windows (stop with `scripts\stop-background.bat`) |
| `npm run autostart:install` | Start on boot |
| `npm run autostart:status` | Check autostart |
| `npm run autostart:uninstall` | Remove autostart |
| `npm run cf:watch` | Run only the Cloudflare Worker keep-alive |

## Discord commands

| Command | Description |
| :--- | :--- |
| `/github sync path:<folder>` | Push a local folder to a GitHub repository |
| `/github track url:<repo>` | Watch a repository for commits and releases |
| `/github autoget url:<repo>` | Schedule automatic pulls into a local folder |
| `.sync` | Prefix shortcut for folder sync (the prefix is set by `PREFIX`) |

## Project layout

```text
src/
  index.ts          entry point
  config.ts         .env loading and validation
  discord/          gateway client, commands, Components V2 messages
  git/              local git commands
  github/           GitHub REST API client
  services/         sync, track, autoget, scheduler, Cloudflare keep-alive
  storage/          JSON store (data/store.json)
scripts/            background, autostart and keep-alive helpers
worker/             Cloudflare Worker
tests/              credential and message checks
```

## License

[MIT](LICENSE)
