# Hi there, I'm Thiago 👋

I am an **Analytics Team Lead & Developer**. Professionally, I bridge the gap between heavy enterprise data infrastructure and business intelligence. At home, I'm a DevOps hobbyist running an extensive self-hosted stack.

> **Note:** This is my new active account. My previous profile was **@thiagobc23** (got locked out, not planning to migrate the stuff to here).

---

### Professional Stack & Expertise
*   **Data & Analytics:** SQL (SSMS), Power BI, PowerApps, Azure
*   **Data Science & Viz:** Python, Pandas, Matplotlib, Plotly, Streamlit
*   **Web Dev:** Python, Flask, SQLite

### HomeLab & Self-Hosted Stack
I manage a containerized home server environment running an automated media, security, and utility stack:

*   **Media & Data:** Plex, Sonarr, Radarr, Prowlarr, Immich, qBittorrent
*   **Infrastructure & Security:** Cloudflared, Vaultwarden, Pi-hole, Gluetun VPN
*   **Monitoring & Automation:** Uptime Kuma, Redis, custom Discord bots

---
Currently I'm spending a lot of my free time on Maquina (Personal OS & Home Automation)
*Status: Active / Private Repository*

**Maquina** is a monolithic, highly modular personal control center and dashboard built to orchestrate my home server infrastructure, personal finances, media automation, and family life. Built completely from scratch using **Python (Flask), SQLite, and Docker**.

It unifies **30+ distinct features** across a unified web UI and a companion Discord automation agent:

<details>
<summary><b>🔍 Expand Full Architecture & Feature Breakdown</b></summary>

### Infrastructure & DevOps Dashboard
*   **System & Docker Health:** Real-time tracking for CPU, GPU, RAM, and active container resource allocation.
*   **Network Network Traffic:** Monitored via connected device logging, Pi-hole DNS metrics, Gluetun VPN connection statuses, and Uptime Kuma heartbeats.
*   **Active Pipelines:** Integrates active `qBittorrent` states, visitor traffic logging, and system image backup statuses.

### Personal CRM & Daily Operations
*   **Health & Lifecycle Tracking:** Mood analytics engine correlated against local weather data, alongside dedicated modules for supplement schedules and a custom journal.
*   **Information Management:** Dynamic CRUD modules for agile task boards (To-Dos/Projects), freeform personal Wiki KB, dynamic grocery lists, and categorized RSS aggregates.

### Advanced Scheduling & Discord Integration (`maquina-agent`)
*   **The Agent:** A custom Discord bot featuring tool-use capabilities using Claude LLM, enforced via execution safety guardrails and multi-tier commands.
*   **Automated Sync:** Pushes automated daily/weekly infrastructure briefings, dynamic calendar event alerts, and system notifications out to Discord.

### Core Financial Engine
*   **Cash Flow Analytics:** Trend analysis modeling historical income vs. expenditure.
*   **Ledger Control:** Monthly automated budget generation handling static recurring streams, active subscriptions, and raw data export functionality.

### Media Aggregator
*   **Plex/Arr Ecosystem:** Direct API integrations hook into Plex libraries, displaying upcoming Sonarr/Radarr drops, handling TMDB trailer feeds, and centralizing media requests.
*   **Webhooks & Ratings:** Rich media metadata enrichment mapping personal ratings alongside system event triggers.

### Ambient Mode & Custom Modules
*   **Smart Display:** Fullscreen low-light UI highlighting active weather calendars and rotating `Immich` photograph pipelines.
*   **Dedicated Family UI:** Tailored schedules built for routine household planning (including hair/skin care lifecycle tracking).

</details>

*Tech Stack: Python (Flask) • SQLite • Redis • Docker • Discord API • Anthropic Claude API • Tailwind/Bootstrap CSS*
