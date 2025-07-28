
# Welcome to the fantasybot wiki!

![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)
---
This is a personal project. 
FantasyBot is designed to enhance your fantasy football experience with a suite of powerful, engaging, and unique features


### Prerequisites
   - Create a [Discord bot](https://discord.com/developers/applications)
   - Register a [Yahoo Fantasy Sports app](https://developer.yahoo.com/apps/)
   - Acquire your [Yahoo Fantasy Football League ID](https://football.fantasysports.yahoo.com/)


   
# ⚙️ Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/vrabit/fantasybot.git
    cd fantasybot
    ```
2.  **Install dependencies using `uv` (recommended):**
    ```bash
    uv sync
    ```
    *Note: If `uv` is not available, you can use `pip install -r requirements.txt` after creating a virtual environment.*

---

3. Create a Yahoo Fantasy Sports app
    - Go to the [Yahoo Developer Dashboard](https://developer.yahoo.com/apps/)
        - [Yahoo Setup Guide](https://github.com/vrabit/fantasybot/wiki/Yahoo-API)
    - Click "Create an App"
    - Set:
        - Application Name: `(any name you want)`
        - OAuth Client Type: `Confidential Client`
        - Permissions: check `Fantasy Sports`

    - After creation, save your `Client ID` and `Client Secret`
    - Set a placeholder Redirect URI, such as `https://localhost/` (you won't need to host this)

---

4. Rename and configure your Yahoo app credentials

    - In the `yfpyauth/` directory, rename:
    `.env.private.example` → `.env.private`

    - Open `.env.private` and fill in the credentials from your Yahoo Developer app:

   ```env
    CONSUMER_KEY=<YAHOO_API_KEY>
    CONSUMER_SECRET=<YAHOO_API_SECRET>
   ```
---

5. Get your Yahoo Fantasy Football League ID

    - Go to your Yahoo Fantasy Football league in a browser

    - Look at the URL — your League ID will appear like this:
    `https://football.fantasysports.yahoo.com/f1/123456` → Your League ID is 123456

---

6. Rename and configure your environment file

    - In the `yfpyauth/` directory, rename:
    `.env.config.example` → `.env.config`

    - Open `.env.config` and set the following values:

    ```env
    LEAGUE_ID=<YOUR_LEAGUE_ID>
    GAME_CODE=NFL
    GAME_ID= # Leave empty to default to the current NFL season
   
    ```
---

7. Set up your Discord bot

    - Create a new [Discord bot application](https://discord.com/developers/applications)

         - [Discord Bot Setup Guide](https://github.com/vrabit/fantasybot/wiki/Discord-Setup)

    - Bot Tab: Enable `Message Content Intent`
     
    - OAuth2 Tab: Generate an invite link using the correct OAuth scopes and permissions (e.g., via the Discord Permissions Calculator)

       🔐 Required OAuth2 Scopes / Permissions
          
         | Action                   | Permission Name                        | Hex Value             |
         | ------------------------ | -------------------------------------- | --------------------- |
         | Slash command usage      | `applications.commands` *(scope only)* | –                     |
         | Bot                      | `bot` *(scope only)*                   | –                     |
         | Manage roles             | `Manage Roles`                         | `0x10000000`          |
         | Send messages            | `Send Messages`                        | `0x00000800`          |
         | Create public threads    | `Create Public Threads`                | `0x00010000`          |
         | Create private threads   | `Create Private Threads`               | `0x00020000`          |
         | Send messages in threads | `Send Messages in Threads`             | `0x00040000`          |
         | Manage messages          | `Manage Messages`                      | `0x00002000`          |
         | Manage threads           | `Manage Threads`                       | `0x04000000`          |
         | Send embedded messages   | `Embed Links`                          | `0x00004000`          |
         | Attach files             | `Attach Files`                         | `0x00002000`          |
         | Read message history     | `Read Message History`                 | `0x00010000`          |
         | Add reactions            | `Add Reactions`                        | `0x00000040`          |
         | Use slash commands       | `Use SlashCommands`                    | `0x00000800`          |
         | Create polls             | `Create Polls`                         | `0x2000000000000`     |


    - Set `Integration Type` to Guild Install
   
    - Use `Generated URL` to invite the bot to your server

---

8.
    In the `discordauth/` directory, rename:
    `.env.discord.example` → `.env.discord`

    Fill in your Discord bot credentials:

     ```env
    DISCORD_TOKEN=<YOUR_DISCORD_BOT_TOKEN>
    APP_ID=<YOUR_DISCORD_APP_ID>
    GUILD_ID=<YOUR_DISCORD_SERVER_ID>

     ```

    ⚠️ GUILD_ID is needed for registering slash commands in a development/test server.

---

## ▶️ Run the bot:
```bash
uv run main.py
```
Once running, interact with the bot in your Discord server to enable features:

* `/set_news`: Designates a channel for Rotowire news updates.
* `/set_transactions_channel`: Sets a channel for automatic fantasy league transaction posts.
* `/set_slap_channel`: Activates slap challenges and assigns a channel for results (requires wagers to be enabled).
* `/enable_wagers`: Enables the wager system and manages the token vault.
    