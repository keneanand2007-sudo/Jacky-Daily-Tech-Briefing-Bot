# 🚀 JACKY — Daily Tech Briefing Bot

<p align="center">
  **Your Personal Daily Developer Intelligence Radar**
  <br/>
  Discover useful GitHub repositories, AI developments, developer tools and technology news — automatically.
</p>

<p align="center">
  ![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python)
  ![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF?logo=githubactions)
  ![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram)
  ![License](https://img.shields.io/badge/License-TBD-lightgrey)
</p>

---

## 📌 About the Project

**JACKY Daily Tech Briefing Bot** is a Python-powered automation project that delivers a structured developer and technology briefing directly to Telegram.

It automatically collects technology news from RSS feeds, discovers interesting GitHub repositories, evaluates their relevance using custom Python logic, filters previously delivered content and generates a formatted daily briefing.

The entire process is automated using GitHub Actions, without requiring a continuously running personal server or an external AI/LLM service.

The goal is simple: **Stay informed, discover useful technologies and learn something new every day.**

## ✨ Key Features

- **GitHub Repository Radar:** Discovers popular and recently updated repositories.
- **AI & Model Updates:** Collects developments from AI and machine learning sources.
- **Developer Tools & Releases:** Tracks useful developer tools and engineering updates.
- **Industry & Security News:** Collects broader technology and security developments.
- **Relevance Scoring:** Uses custom Python keyword-weighting and scoring logic to rank GitHub repositories.
- **Smart News Filtering:** Filters outdated, duplicate and previously delivered news.
- **Structured Briefings:** Organizes information into readable Telegram sections.
- **Original Source Links:** Provides direct links to articles and repositories.
- **YouTube Explainer Links:** Generates relevant YouTube search links for learning.
- **Automatic Telegram Delivery:** Sends the briefing through the Telegram Bot API.
- **Persistent History:** Tracks previously delivered content to reduce repetition.
- **Automated Scheduling:** Uses GitHub Actions to execute the Python script.

## 📰 Briefing Categories

Every briefing is organized into three main news categories:

| Category | What it covers |
|---|---|
| 🛠️ Developer Tools | Developer tools, releases and engineering workflows |
| 🧠 AI & Models | AI models, LLMs, machine learning and AI research |
| 🌐 Industry & Security | Technology industry developments and security |

The briefing also includes a separate GitHub repository discovery section.

## ⚙️ How It Works

The automation follows this workflow:

1. **GitHub Actions Trigger:** Starts the workflow automatically according to its configured schedule or through a manual trigger.
2. **Environment Setup:** Checks out the repository, installs Python and required dependencies.
3. **GitHub Discovery:** Queries the GitHub Search API to discover recently active repositories.
4. **News Collection:** Reads configured RSS feeds and collects recent articles.
5. **Filtering & Ranking:** Applies custom Python logic to evaluate relevance, remove duplicates and select useful content.
6. **Briefing Generation:** Builds a structured Telegram message containing repositories, news summaries, explanations and source links.
7. **Telegram Delivery:** Sends the formatted briefing through the Telegram Bot API.
8. **History Management:** Saves successfully delivered items to prevent unnecessary repetition in future runs.
9. **GitHub History Sync:** Commits and pushes updated history to the repository.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.14 | Main automation engine |
| GitHub Actions | Workflow automation and scheduling |
| GitHub Search API | Repository discovery |
| RSS Feeds | Technology news collection |
| Requests | HTTP requests and API communication |
| Feedparser | RSS feed parsing |
| Python Dateutil | Date parsing |
| Telegram Bot API | Automated message delivery |
| JSON | Persistent briefing history |

## 📂 Project Structure

```text
Jacky-Daily-Tech-Briefing-Bot/
│
├── .github/
│   └── workflows/
│       └── main.yml
│
├── data/
│   └── seen_items.json
│
├── main.py
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/keneanand2007-sudo/Jacky-Daily-Tech-Briefing-Bot.git

cd Jacky-Daily-Tech-Briefing-Bot
```

### 2. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Configure Telegram Credentials

Create a Telegram bot using [@BotFather](https://t.me/BotFather).

Obtain your bot token and configure the destination chat ID.

Set the following environment variables:

```text
TELEGRAM_BOT_TOKEN
TELEGRAM_CHAT_ID
```

### 4. Configure GitHub Secrets

Open your repository:

**Settings → Secrets and variables → Actions → New repository secret**

Add these two secrets:

| Secret | Description |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Telegram bot authentication token |
| `TELEGRAM_CHAT_ID` | Destination Telegram chat ID |

Never commit bot tokens or private credentials to the repository.

### 5. Run Locally

After configuring the environment variables:

```bash
python main.py
```

The script will collect eligible repositories and news, generate the briefing and attempt Telegram delivery.

## ⏰ Automated Execution

GitHub Actions handles the scheduled execution.

Workflow configuration:

```text
.github/workflows/main.yml
```

The workflow supports:

- Scheduled execution.
- Manual execution through `workflow_dispatch`.
- Automatic dependency installation.
- Python script execution.
- Persistent history updates through Git commits.

**Intended schedule:** Every day at 09:00 AM IST.

The current repository workflow should be configured with this cron expression:

```yaml
- cron: "30 3 * * *"
```

GitHub scheduled workflows use UTC by default.

## 🧠 Smart History Management

JACKY maintains its history in:

```text
data/seen_items.json
```

This file tracks previously delivered news and repositories.

Current filtering configuration:

- News freshness window: 7 days.
- History retention: 60 days.
- Repository rediscovery cooldown: 14 days.
- Maximum repositories per briefing: 4.
- Maximum news items per briefing: 8.

This helps keep briefings relevant and reduces repeated content.

## 🔐 Security

- Telegram credentials are stored in GitHub Actions Secrets.
- Credentials are read through environment variables.
- No private bot credentials should be committed to Git.
- GitHub Actions uses repository permissions to synchronize briefing history.

## 🎯 Project Goal

JACKY is built to make daily technology learning easier and more consistent.

Instead of manually checking multiple technology websites and GitHub repositories every morning, this automation brings selected developments together in one organized Telegram briefing.

**Discover. Explore. Learn. Build. Repeat.**

---

<p align="center">
  **JACKY — Built for continuous learning. 🚀**
</p>

<p align="center">
  Made with Python, GitHub Actions and a passion for technology.
</p>