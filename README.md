![Naim Almousa — Python and n8n automation](portfolio/naim-almousa.svg)

Python & n8n Automation Developer | API integrations, order sync and inventory tools. Software Engineering student open to freelance and part-time work.

Jordan University of Science and Technology · Jordan, UTC+3

## Hire me

[![SDK](https://img.shields.io/badge/SDK-2455D6?style=for-the-badge)](https://sdk.enterprises/en/profiles/naim-a) [![Email](https://img.shields.io/badge/Email-334155?style=for-the-badge)](mailto:almousanaeem3@gmail.com) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/naim-almousa-265125426/) [![Fiverr](https://img.shields.io/badge/Fiverr-087E53?style=for-the-badge)](https://www.fiverr.com/naeem_almousa)

[![KHAMSAT](https://img.shields.io/badge/KHAMSAT-A34A08?style=for-the-badge)](https://khamsat.com/user/naim_almousa) [![MOSTAQL](https://img.shields.io/badge/MOSTAQL-12699E?style=for-the-badge)](https://mostaql.com/u/Naeem_almousa) [![BotPool](https://img.shields.io/badge/BotPool-5943B5?style=for-the-badge)](https://botpool.ai/naim-almousa)

<img src="https://cdn.simpleicons.org/n8n/EA4B71" width="30" height="30" alt="n8n"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/python/python-original.svg" width="30" height="30" alt="Python"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/javascript/javascript-original.svg" width="30" height="30" alt="JavaScript"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/nodejs/nodejs-original.svg" width="30" height="30" alt="Node.js"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/sqlite/sqlite-original.svg" width="30" height="30" alt="SQLite"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/docker/docker-original.svg" width="30" height="30" alt="Docker"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/linux/linux-original.svg" width="30" height="30" alt="Linux"> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/git/git-original.svg" width="30" height="30" alt="Git">

### Selected engineering results

| Project | Local result or documented status |
| --- | --- |
| [NEXORA](https://github.com/n3emmm/nexora-business-operations-platform/blob/main/TEST_REPORT.md) | Replaying the same 250 orders added no duplicates. Recovery resumed at page two in the recorded demo. |
| [Order sync](https://github.com/n3emmm/automated-order-synchronization-n8n) | The mock sheet added 250 orders across five pages. Replay skipped all 250 with no writes. |
| [Arabic Store Management](https://github.com/n3emmm/arabic-store-management#deployment-status-on-14-december-2026) | At the December 2026 check, the monitor read orders. Automatic imports and reservations were off. |

## [NEXORA](https://github.com/n3emmm/nexora-business-operations-platform) · Business operations and automation

**Can you restart a failed import and still trust the sales report?** I built NEXORA so an operator can trace an order from a supplier API to the sales ledger, see exactly where a job stopped and decide when to resume.

> **Recording versions** · Both videos show n8n **2.20.0**. Release candidate **1.1.0-rc.2** targets n8n **2.50.16**. The videos illustrate the workflow. See the [test report](https://github.com/n3emmm/nexora-business-operations-platform/blob/main/TEST_REPORT.md) for version-specific evidence.

[**Trailer · 0:54**](https://github.com/n3emmm/nexora-business-operations-platform/releases/download/v1.1.0-rc.2/trailer.mp4) &nbsp; · &nbsp; [**Technical walkthrough · 4:45**](https://github.com/n3emmm/nexora-business-operations-platform/releases/download/v1.1.0-rc.2/walkthrough.mp4) &nbsp; · &nbsp; [Screenshot gallery](https://github.com/n3emmm/nexora-business-operations-platform/blob/main/docs/Gallery.md)

[![NEXORA dashboard showing sales, gross profit and 511 orders in the selected 30 days](https://github.com/n3emmm/nexora-business-operations-platform/raw/v1.1.0-rc.2/portfolio/live-updated.png)](https://github.com/n3emmm/nexora-business-operations-platform)

**Recorded local demo · 715 synthetic orders + 250 imported = 965 in the ledger**

I made the simulated supplier return three HTTP 503s on page two. NEXORA opened an incident. Because SQLite saved page one and its checkpoint together, I could approve recovery from page two. The incident closed after the final page was verified. The dashboard above shows a 30-day window of the full ledger.

Four real [n8n workflows](https://github.com/n3emmm/nexora-business-operations-platform/tree/main/workflows) handle imports, follow-up drafts, daily reports and recovery. The English and Arabic dashboard connects customer records to financial analytics. This is a local Docker demo with synthetic data. [Regression CI](https://github.com/n3emmm/nexora-business-operations-platform/actions/runs/50512908788) passed 12 backend tests and four Playwright scenarios. Live n8n checks are documented separately.

[Source](https://github.com/n3emmm/nexora-business-operations-platform) · [Architecture](https://github.com/n3emmm/nexora-business-operations-platform/blob/main/ARCHITECTURE.md) · [Test evidence](https://github.com/n3emmm/nexora-business-operations-platform/blob/main/TEST_REPORT.md) · [Limitations](https://github.com/n3emmm/nexora-business-operations-platform/blob/main/KNOWN_LIMITATIONS.md) · [Release](https://github.com/n3emmm/nexora-business-operations-platform/releases/tag/v1.1.0-rc.2)

## Project gallery

| Operations & data | Business applications |
| :--- | :--- |
| [![Arabic dashboard with synthetic sales figures](portfolio/operations.png)](https://github.com/n3emmm/arabic-store-management) | [![English inventory with sample products and available stock](portfolio/inventory.png)](https://github.com/n3emmm/store-manager-international-v2) |
| **[Arabic Store Management](https://github.com/n3emmm/arabic-store-management)** · The screenshot uses sample data. A store owner can check stock and record a negotiated price on mobile. Python and SQLite run on Oracle Cloud. Website order monitoring is read-only. | **[Store Manager International V2](https://github.com/n3emmm/store-manager-international-v2)** · One store can track stock, orders and profit in Arabic or English on a single computer. Public demo and tests, private commercial source. |
| [![Order workflow with page fetching and retry paths](portfolio/orders.png)](https://github.com/n3emmm/automated-order-synchronization-n8n) | [![Quotation workflow with draft search and checkpoints](portfolio/quotes.png)](https://github.com/n3emmm/automated-quotation-follow-up-n8n) |
| **[Order synchronization](https://github.com/n3emmm/automated-order-synchronization-n8n)** · Keep a sheet in sync when an API retries a page. The local n8n fixture covers HTTP 429 retries and recovery after interrupted writes. | **[Quotation follow-up](https://github.com/n3emmm/automated-quotation-follow-up-n8n)** · Track due quotes in Sheets and check for an existing Gmail draft before creating another. The sales team reviews each draft. |
| [![Reporting workflow with a separate rejection alert](portfolio/data.png)](https://github.com/n3emmm/order-data-cleaning-report) | [![Gmail support workflow with a human review branch](portfolio/support.png)](https://github.com/n3emmm/ai-gmail-customer-support-automation) |
| **[Order data cleaning](https://github.com/n3emmm/order-data-cleaning-report)** · A Python script normalizes CSV exports and explains rejected rows. An optional n8n webhook routes summaries to Sheets and Telegram. | **[Gmail support triage](https://github.com/n3emmm/ai-gmail-customer-support-automation)** · Gemini classifies incoming requests. The n8n workflow prepares drafts for review and leaves ambiguous messages for a person. |

## How I build

- **Applications and data** · Python, JavaScript, Node.js and SQLite. [NEXORA’s schema](https://github.com/n3emmm/nexora-business-operations-platform/blob/main/DATABASE_SCHEMA.md) keeps order lines and their original costs together.
- **Integrations** · REST APIs, webhooks and n8n. [Order intake](https://github.com/n3emmm/store-order-automation) validates incoming records. [Daily reporting](https://github.com/n3emmm/daily-sales-report) joins orders to prices.
- **Deployment** · Docker Compose for local evaluation. [Linux deployment](https://github.com/n3emmm/arabic-store-management/blob/main/ARCHITECTURE.md) with Gunicorn, Caddy and systemd.
- **Reliability** · I test retries, interrupted writes and [backup restoration](https://github.com/n3emmm/nexora-business-operations-platform/blob/main/BACKUP_RECOVERY.md). A successful workflow run only tells part of the story. I check what changed in the ledger.

I’m currently studying how databases handle concurrent writes and how to design recovery tests for failures between services.

## Tell me about your project

[Email me](mailto:almousanaeem3@gmail.com) with the tools you use, the step that takes the most time and what you want to happen instead. Please leave out credentials and customer data.
