# Signaalbot

Signaalbot (*signaal* is the Dutch word for signal) is a lightweight, extensible Signal bot built in Python. It polls for incoming messages via [signal-cli](https://github.com/AsamK/signal-cli), routes `/command`-style messages to pluggable command apps, and logs all traffic to daily text files.

## Prerequisites

- Python 3.13+
- [uv](https://docs.astral.sh/uv/) - package and project manager
- [signal-cli](https://github.com/AsamK/signal-cli) - local Signal CLI backend
- A phone number registered with Signal (or an existing account to link)

## Installation

### Docker (recommended)

Pre-built images are available on Docker Hub. You only need Docker and the compose file:

```bash
curl -O https://raw.githubusercontent.com/startung/signaalbot/main/docker-compose.yml
```

Create a `.env` file with at minimum:
```
SIGNAL_PHONE_NUMBER=+YOUR_PHONE_NUMBER
ALLOWED_SENDERS=+YOUR_NUMBER
```

Then follow the [[Configuration Reference#deployment-with-docker-compose]] guide for signal-cli registration and startup.

### From source

```bash
git clone https://github.com/startung/signaalbot.git
cd signaalbot
uv sync
cp .env.example .env
```

Set `SIGNAL_PHONE_NUMBER` in `.env`. See [[Configuration Reference]] for all options, signal-cli setup, and deployment.

## Running the bot

```bash
# Normal mode (requires signal-cli and a configured .env)
uv run python -m signal_bot

# Interactive CLI mode - test commands without signal-cli
uv run python -m signal_bot --cli

# Enable debug logging
uv run python -m signal_bot --debug
```

### CLI mode

The `--cli` flag starts an interactive REPL for testing command routing without signal-cli running. Messages are simulated from a fixed fake sender (`+440000000000`) - add it to `ALLOWED_SENDERS` in `.env` so it isn't blocked by the whitelist.

```
Signaalbot CLI - bot account: +441234567890
Simulating messages from: +440000000000
Type a message and press Enter. Ctrl+D or empty input to quit.

> /help
[bot] Available commands: ...
> /date start
[bot] Entered date mode. ...
> London
[bot] London: Thursday 2026-02-19 10:30:00 GMT
> /date end
[bot] Exited date mode.
```

## Built-in commands

| Command | Description |
|---|---|
| `/test <text>` | Reverses the text you send |
| `/date [city]` | Shows current date/time, optionally for a city |
| `/date set City, Country` | Saves a default city for `/date` |
| `/help` | Lists all registered commands |

## Further reading

- [[Configuration Reference]] - all `.env` variables, signal-cli setup, deployment
- [[Developing a New App]] - add your own `/command` in minutes
- [[Architecture]] - how the message flow and module system work
