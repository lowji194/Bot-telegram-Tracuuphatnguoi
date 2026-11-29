# Vietnam Traffic Violation Lookup Bot (Python)

A Telegram bot that helps vehicle owners in Vietnam look up recorded traffic violations and manage their own registered license plates.

[Tiếng Việt — setup and usage](README.md) · [MIT License](LICENSE)

## Features

- Register and list vehicle plates for personal tracking.
- Query an external traffic violation data service.
- Navigate the interactive Telegram menu.
- Receive scheduled weekly lookup notifications.

## Requirements

Python, the dependencies in requirements.txt, a Telegram bot created for your own use, and access to the configured external data service.

## Setup

```bash
git clone https://github.com/lowji194/Bot-telegram-Tracuuphatnguoi.git
cd Bot-telegram-Tracuuphatnguoi
pip install -r requirements.txt
```

Review [.env.example](.env.example) and configure TELEGRAM_BOT_TOKEN securely in the process environment. Do not reuse published sample values.

```bash
python bot.py
```

Use the Telegram menu to register or look up a vehicle you own or are authorized to check.

## Data and limitations

The project stores registered plates in a local JSON file. Protect that data and the bot token. Results depend on the external lookup service; absence of a result is not proof that no violation exists. For authoritative information, consult the relevant Vietnamese traffic authority. Respect verification challenges and service limits.

## Troubleshooting

Check bot token configuration, dependency installation, network connectivity and external service availability. Use synthetic plates or redacted logs when reporting a bug.

## License

[MIT](LICENSE). Maintained by [lowji194](https://theloi.io.vn). Independent project, not a government service.
