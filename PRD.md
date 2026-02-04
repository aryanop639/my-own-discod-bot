# Product Requirements Document (PRD)

## Product Name
**Carlix**

## Product Type
Discord Utility, Moderation & Automation Bot

---

## Tech Stack
- Node.js (18+)
- discord.js v14
- Supabase (PostgreSQL)
- Hosted on Wispbyte

---

## Product Purpose
**Carlix** is an all-in-one Discord bot inspired by Carl-bot, designed to handle moderation, automation, reaction roles, logging, and server utilities through modern slash commands.

---

## Target Users
- Discord server owners
- Moderators & admins
- Community managers
- Small to medium Discord servers

---

## Core Features & Commands

---

## 1. Moderation System

### Commands
- `/ban <user> [reason]`
- `/unban <user>`
- `/kick <user> [reason]`
- `/timeout <user> <time> [reason]`
- `/untimeout <user>`
- `/purge <amount>`
- `/slowmode <seconds>`
- `/lock`
- `/unlock`
- `/nick <user> <nickname>`

### Requirements
- Permission checks
- Optional reason support
- Logged to moderation logs

---

## 2. Warning System

### Commands
- `/warn <user> <reason>`
- `/warnings <user>`
- `/clearwarnings <user>`
- `/removewarn <warn_id>`

### Requirements
- Stored in database
- Per-guild warnings
- Moderator tracked

---

## 3. Reaction Roles

### Commands
- `/reactionrole create`
- `/reactionrole add`
- `/reactionrole remove`
- `/reactionrole delete`
- `/reactionrole list`

### Features
- Emoji → role mapping
- Persistent storage
- Supports multiple roles per message

---

## 4. Welcome & Goodbye System

### Commands
- `/welcome enable`
- `/welcome disable`
- `/welcome setmessage`
- `/welcome setchannel`
- `/welcome test`
- `/goodbye enable`
- `/goodbye disable`
- `/goodbye setmessage`

### Variables
- `{user}`
- `{username}`
- `{server}`
- `{membercount}`

---

## 5. Auto-Role System

### Commands
- `/autorole set <role>`
- `/autorole remove`
- `/autorole status`

---

## 6. Logging System

### Commands
- `/log set <channel>`
- `/log enable <event>`
- `/log disable <event>`
- `/log status`

### Events Logged
- Message delete/edit
- Member join/leave
- Role add/remove
- Ban / Kick / Timeout
- Channel create/delete
- Nickname changes

---

## 7. AutoMod System

### Commands
- `/automod enable <type>`
- `/automod disable <type>`
- `/automod setaction <type> <action>`
- `/automod status`

### Filters
- Spam
- Mass mentions
- Links
- Discord invites
- Bad words

### Actions
- Delete
- Warn
- Timeout
- Kick

---

## 8. Tags / Custom Commands

### Commands
- `/tag create <name> <content>`
- `/tag edit <name> <content>`
- `/tag delete <name>`
- `/tag list`
- `/tag info <name>`

---

## 9. Utility Commands

### General
- `/ping`
- `/uptime`
- `/help`
- `/about`

### User & Server
- `/userinfo [user]`
- `/serverinfo`
- `/avatar [user]`
- `/banner [user]`
- `/roleinfo <role>`

### Admin Utilities
- `/embed create`
- `/say <message>`
- `/poll <question>`

---

## Database (Supabase)

### Tables
- `guild_config`
- `reaction_roles`
- `warnings`
- `tags`
- `automod`
- `logs_config`

### Requirements
- One config per guild
- Indexed by `guild_id`
- Persistent across restarts

---

## Security Requirements
- Environment variables for secrets
- Permission validation on every command
- Rate limiting for spam prevention
- Error logging & safe failure handling

---

## Non-Functional Requirements
- Slash commands only
- Fast response time (<500ms)
- Low memory & CPU usage
- Modular, scalable code structure

---

## Ownership
- Product Owner: Aryan
- Developer: Aryan
- Hosting: Wispbyte

---

## Status
In Active Development
