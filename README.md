# SafeBatch AI 1.0.0 (release)

**Food safety monitoring for critical control points, with an AI assistant that explains and never decides.**

SafeBatch AI watches the temperature and pressure of the machines that keep food safe (pasteurizers, retorts, chillers, freezers). When a reading breaks a critical limit, it holds the batch and emails the supervisor, with QA in copy. A monitoring agent warns before a limit is broken and sends alerts by email and Telegram. Technicians record the root cause, and every solved problem goes into a knowledge bank that an AI can search.

> Final Capstone Project, December 2026, by Nurin Qistina. All company data, machines and people are made up.

This repository holds the **released application only**. It contains no source code.

## What is here

| File | What it is |
|---|---|
| `safebatch-ai-1.0.0-images.tar.gz` | The application (two Docker images). Download it from **Releases**, on the right of this page |
| `docker-compose.yml` | Runs the application |
| `env.example` | Settings to copy into `.env` |
| `CHECKSUM.txt` | SHA-256 of every file, to check that nothing was changed |
| `CHECKSUM.txt.asc` | GPG signature of `CHECKSUM.txt`, made by the developer |
| `safebatch-ai-signing-key.asc` | The developer's public key, to check the signature |
| `LICENSE` | End-User License Agreement: free to use, no copying, editing or redistributing |

## Check the download (optional)

```
gpg --import safebatch-ai-signing-key.asc
gpg --verify CHECKSUM.txt.asc CHECKSUM.txt          # must say "Good signature"
```

Then compare the SHA-256 of the images file with the line in `CHECKSUM.txt`:

```
# Windows PowerShell
Get-FileHash safebatch-ai-1.0.0-images.tar.gz -Algorithm SHA256
# Linux or macOS
sha256sum safebatch-ai-1.0.0-images.tar.gz
```

The application also checks itself: at every start the backend compares its own files with the SHA-256 values recorded when it was built. If a file was changed, it shows *"Integrity check failed - this copy may have been modified"* and does not start. `http://localhost:8000/health` shows `"integrity": "ok"`.

## Run it

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```
docker load -i safebatch-ai-1.0.0-images.tar.gz
copy env.example .env            (Linux/macOS: cp env.example .env)
```

Open `.env` and set at least `DB_PASSWORD` (letters and digits) and `DEMO_PASSWORD` (12+ characters). Gmail and Telegram settings are optional.

```
docker compose up -d
docker compose run --rm setup
docker compose --profile demo up -d
```

Open **http://localhost:3000**. The demo accounts are listed after `setup` finishes; they all use `DEMO_PASSWORD`. At first login, read and accept the license agreement.

## Bring your own OpenAI key

The AI features (assistant, past cases, photo descriptions, report summaries) use **your own OpenAI API key**. Log in as admin, open **Admin → AI settings**, paste your key and press **Check and save**. It is checked with OpenAI, saved encrypted and never shown again. Without a key, everything else still works: readings, batch holds, alerts, reports and the monitoring agent.

## License

Copyright (c) 2026 Nurin Qistina. All rights reserved. See [LICENSE](LICENSE).
