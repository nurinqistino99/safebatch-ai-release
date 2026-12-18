# SafeBatch AI (release)

**Food safety monitoring for critical control points, with an AI assistant that explains and never decides.**

SafeBatch AI watches the temperature and pressure of the machines that keep food safe (pasteurizers, retorts, chillers, freezers). When a reading breaks a critical limit, it holds the batch and emails the supervisor, with QA in copy. A monitoring agent warns before a limit is broken and sends alerts by email and Telegram. Technicians record the root cause, and every solved problem goes into a knowledge bank that an AI can search.

> Final Capstone Project, December 2026, by Nurin Qistina. All company data, machines and people are made up.

This repository holds the **released application only**: no source code.

## What is here

| File | What it is |
|---|---|
| `LICENSE` | End-User License Agreement: free to use, no copying, editing or redistributing |
| `docker-compose.yml` | Runs the released application (coming with the first release) |
| `CHECKSUM.txt` | SHA-256 values to check that the release was not changed (coming with the first release) |

## Bring your own OpenAI key

The AI features (assistant, past cases, photo descriptions, report summaries) use **your own OpenAI API key**. Without a key, everything else still works: readings, batch holds, alerts, reports and the monitoring agent.

## License

Copyright (c) 2026 Nurin Qistina. All rights reserved. See [LICENSE](LICENSE).
