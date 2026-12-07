# 🎮 Passione Bot

The all-in-one Discord bot for the **Passione Studios** server. It runs as a single process with one token. It hooks into the channels and roles that already exist in the server and **replaces the old Setup Bot**: it publishes the rules, FAQ and links, and takes over the `🧠 Head Bot` role.

| Module | What it does |
|---|---|
| ✅ Verification | Rules embed + **✅ I accept the rules** button in `📜・rules` → grants `👤 Member` |
| 🎭 Self-assignable roles | Panel in `🎭・roles`: Notifications and Engines as toggle buttons, Skills as a multi-select menu |
| 👋 Welcome | Embed in `👋・welcome` for every new member |
| 🎫 Tickets | Panel in `🆘・support` → private ticket channels in `🎟️ TICKETS`, with a transcript saved on close |
| 📋 Moderation logs | Joins/leaves, kicks, bans, unbans, timeouts, role changes, deleted/edited messages and created/deleted channels in `📋・mod-log` |
| 🐞 Bug reports | `/bug` form → report in `🐞・bug-reports` with a thread and status buttons |
| 📓 Devlogs and releases | `/devlog`, `/release`, `/playtest` with role pings |
| 🔨 Moderation | `/warn`, `/timeout`, `/kick`, `/ban`, `/unban`, `/clear`, `/slowmode`, `/lock`, `/unlock`, `/warnings`, `/delwarn` |
| 📜 Server content | Rules, FAQ and links, published and pinned (formerly done by the Setup Bot) |

---

## Commands

### Everyone

| Command | What it does |
|---|---|
| `/bug` | Opens a form: Game, Version, What happens, How to reproduce, Severity. Posts the report in `🐞・bug-reports` and opens a thread for discussion. Requires `👤 Member`. |

### Team (`TEAM` = Founder, Co-Founder, Lead Developer, Admin, Developer, Artist, Sound Designer, Game Designer, Tester)

| Command / button | What it does |
|---|---|
| `/devlog` | Form with Title, Project, Body and an optional image URL. Posts in `📓・devlog` and pings `📓 Devlogs`. |
| `/playtest` | Form with Game, Build, Instructions and Deadline. Posts in `🧪・playtests`, pings `🧪 Playtests`, and creates a temporary `🧪 PT · <game> <build>` role plus a private thread. **✋ Join** gives the role and adds the user to the thread. **🏁 End playtest** deletes the role and locks the thread. |
| Bug buttons | **🔍 Investigating**, **✅ Fixed**, **❌ Not a bug**: update the report and ping the reporter in its thread. |

### Admins (`ADMIN_PLUS` = Founder, Co-Founder, Lead Developer, Admin)

| Command | What it does |
|---|---|
| `/release` | Form with Game, Version, Changelog and Download link. Posts in `🆕・releases-and-updates` and pings `🚀 Releases`. |
| `/panel <name>` | Publishes a panel in its channel, or **updates** it if it is already there (no duplicates). Names: `verification`, `roles`, `tickets`, `faq`, `links`, `all`. |

### Moderators (`MOD_PLUS` = ADMIN_PLUS + Head Moderator, Moderator)

These commands are hidden from regular members: they require the **Timeout Members** permission. The bot also checks the roles itself. Every action is logged in `📋・mod-log`.

| Command | What it does |
|---|---|
| `/warn <user> <reason>` | Adds a warning (saved in `data/warnings/`) and DMs the user |
| `/warnings <user>` | Lists the user's warnings with their IDs |
| `/delwarn <id>` | Removes a warning |
| `/timeout <user> <duration> [reason]` | Times the user out: `10m`, `2h`, `1d`, `1h30m`… (max `28d`). `0` removes the timeout. |
| `/kick <user> [reason]` | Kicks the user |
| `/ban <user> [reason] [delete_messages]` | Bans the user, optionally deleting their recent messages |
| `/unban <user_id> [reason]` | Unbans a user by ID |
| `/clear <amount>` | Deletes the last 1–100 messages (Discord does not allow bulk-deleting messages older than 14 days) |
| `/slowmode <seconds>` | Sets slowmode (0 turns it off, max 21600) |
| `/lock [reason]` / `/unlock` | Stops `@everyone` and `👤 Member` from writing in this channel, then restores the exact previous permissions |

Moderators can't act on someone whose highest role is equal to or above their own. The server owner and `OWNER_IDS` can.

### Owner

| Command | What it does |
|---|---|
| `/server` | Lists the servers the bot is in, with permissions and its top role |

---

## Tickets

1. **🎫 Open a ticket** in `🆘・support` → choose a type: `❓ Question`, `🐞 Bug / technical issue`, `🤝 Collaboration`, `🧑‍💻 Team application` or `🚨 Report`.
2. **Team application** opens a form first: desired role, portfolio/links, experience, weekly availability.
3. A `🎫・<type>-<username>` channel is created in `🎟️ TICKETS`. Only the author and `STAFF` can see it, and `🎫 Support` is pinged.
4. Each user can have **one open ticket**. If they already have one, the bot links it instead of opening a new one.
5. **🔒 Close** (the author or staff): the author loses access, the channel is renamed `🔒・closed-…`, and the transcript is posted in `📥・bot-log` as a `.txt` file.
6. **🗑️ Delete** (staff only) deletes the channel.

## Source code

The source code is private. This page shows what the project does.
Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

---

Made by **Stefano Patti** · Commissions open: [pattideveloping.web.app](https://pattideveloping.web.app)
