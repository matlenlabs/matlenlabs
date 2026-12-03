# Matlen Labs

Hi, I'm Matt, a software developer. Matlen Labs is where I build, and write up, experiments in local AI, home infrastructure and personal apps.

## Now building

- **Home AI lab:** family storage and photos on TrueNAS, with Claude for planning and reasoning and local models (Ollama) for private, bulk work like tagging and transcription.
- **Data rescue and dedupe:** consolidating years of old drives and cloud accounts into one organized, backed-up library. Every file is hashed, copied (never moved) and re-read to verify before an old drive is retired.
- **Personal apps:** small tools that run on my own hardware and use AI where it actually helps.

## How I work

- **Local first.** Private data stays on hardware I own.
- **Copy, never move.** Nothing is deleted until it exists in two verified places.
- **Metadata, not contents.** Local models read the files and write notes to an index; the cloud assistant only reasons over the index.
- **Everything as code.** Setup, config and decisions live in git.

## Learned the hard way

- Windows silently strips trailing dots and spaces from folder names, so some archive members can never be written under their own names.
- A long read-only report on a SQLite database can block a writer's commit and stop an ingest.
- "Sleep: never" isn't enough. Windows Modern Standby can freeze long jobs, so they belong on an always-on machine.

## Stack

TrueNAS (ZFS), Tailscale, Ollama, rclone, SQLite, Python, Claude Code.
