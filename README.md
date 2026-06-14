
# Project Title

A brief description of what this project does and who it's for

# Vector

Vector is a multi-purpose Slack bot built for the Hack Club Slack workspace. It combines AI chat, developer tools, NASA apod, reminders, and utility commands into a single bot powered by Slack Bolt and Node.js.

> **Fun fact:** VECTOR stands for *Very Efficient Communications, Tracking, Operations, and Reporting*.

### AI Usage Declaration

AI was used for debugging code and to generate the profile picture and the banner image of Vector.


## Features

### AI Assistant

* `@Vector <message>` — Chat with Vector directly in channels or threads
* Powered by Groq + Llama
* Uses recent channel and thread context to answer questions and summarize discussions
* Created specifically for the Hack Club workspace

### Space

* `/vector-apod` — NASA's Astronomy Picture of the Day (handles video days gracefully)
* `/vector-earth` — Latest image of Earth from NASA's EPIC instrument

### Dev Tools

* `/vector-github <username>` — GitHub profile summary, follower count, and recently updated repositories
* `/vector-leetcode` — Today's LeetCode daily challenge with difficulty and topic tags

### Reminders

* `/vector-remind "<message>" YYYY-MM-DD HH:MM` — Set a reminder (UTC)
* `/vector-reminders` — List your pending reminders
* `/vector-unremind <id>` — Cancel a reminder

Reminders are checked every 60 seconds and delivered via direct message.

### Utilities

* `/vector-ping` — Check if Vector is alive
* `/vector-weather <city>` — Current weather conditions
* `/vector-define <word>` — Dictionary definitions with examples

### Fun

* `/vector-catfact` — Random cat fact
* `/vector-joke` — Random joke
* `/vector-hello` — Say hi to Vector

### Meta

* `/vector-about` — About Vector, links, and credits
* `/vector-help` — Full command list

---

## Tech Stack

Vector is built with *Node.js* and *Slack Bolt* running in Socket Mode. External API requests are handled through *axios*, while AI-powered chat is provided by Groq using Meta's Llama 3.1 8B Instant model. Reminder data is stored locally in a JSON file. The bot is currently deployed on Nest and runs continuously as a systemd-managed service.

---

## APIs Used

| Feature            | API                 | Key Required? |
| ------------------ | ------------------- | ------------- |
| `/vector-apod`     | NASA APOD API       | Yes           |
| `/vector-earth`    | NASA EPIC API       | No            |
| `/vector-weather`  | wttr.in             | No            |
| `/vector-define`   | Free Dictionary API | No            |
| `/vector-github`   | GitHub REST API     | YES      |
| `/vector-leetcode` | alfa-leetcode-api   | No            |
| AI Chat            | Groq API            | Yes           |
| `/vector-joke`     | Official Joke API   | No            |
| `/vector-catfact`  | Cat Facts API       | No            |

---

## Self-Hosting Guide

Vector runs in Socket Mode, so it does not require a public URL, reverse proxy, domain name, or webhook endpoint.

### 1. Clone the repository

```bash
git clone https://github.com/genix2600/Vector-slack-bot.git
cd Vector-slack-bot
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create a Slack App

1. Go to https://api.slack.com/apps
2. Create a new app from scratch.
3. Enable **Socket Mode**.
4. Generate an App-Level Token with:

```text
connections:write
```

### 4. Configure OAuth Scopes

Add the following Bot Token Scopes:

```text
commands
chat:write
app_mentions:read
channels:history
```

Install the app to your workspace and copy the Bot User OAuth Token:

### 5. Create Slash commands
You'll figure it out on your own.

### 6. Configure Event Subscriptions

Enable Event Subscriptions and subscribe to:

```text
app_mention
```

This allows users to chat with Vector using:

```text
@Vector hello
```

### 7. Get API Keys

#### NASA

Required for:

```text
/vector-apod
```

Get a free key:

https://api.nasa.gov

#### GitHub 


#### Groq

Required for AI chat.

Get a key:

https://console.groq.com

### 8. Configure Environment Variables

Create a `.env` file:

```env
SLACK_BOT_TOKEN=xoxb-your-token
SLACK_APP_TOKEN=xapp-your-token

NASA_API_KEY=your-nasa-key
GITHUB_TOKEN=your-github-token

GROQ_API_KEY=your-groq-key
```

don't commit .env pls

### 9. Run Vector

```bash
node index.js
```

Successful startup:

```text
Vector is running!
```

---


---

## Notes

* Reminder times are stored and processed in UTC.
* NASA APOD occasionally returns videos instead of images.
* Reminders are stored in `reminders.json`.
* AI responses use recent Slack conversation history for context.


---

## Project Links

**GitHub Repository**

https://github.com/genix2600/Vector-slack-bot

**Stardance Project**

https://stardance.hackclub.com/projects/17377

---

## License

MIT © 2026 Aaryaman Vaidya

---

## Author

Built by Aaryaman Vaidya

GitHub: https://github.com/genix2600
