# Professional Discord Bot System

A production-ready, feature-rich Discord bot built with discord.py 2.0+ for large servers.

## 🌟 Features

### Core Systems
- **Modular Cog Architecture** - Organized, maintainable code structure
- **Hybrid Commands** - Both prefix and slash commands supported
- **Dynamic Prefix System** - Custom prefixes per server
- **Comprehensive Error Handling** - User-friendly error messages
- **Advanced Logging** - Detailed logging to file and console
- **Per-Guild Configuration** - Customizable settings per server

### 🛡️ Moderation
- Kick, Ban, Unban members with reasons
- Warning system with history
- Timeout/Untimeout members
- Message purging (bulk delete)
- Slowmode control
- Channel lock/unlock
- Comprehensive mod logging

### ⚙️ Administration
- Custom prefix per server
- Welcome/Leave messages with variables
- Auto-role for new members
- Log channel configuration
- Mass role assignment
- Server settings management
- Announcement system

### 📊 Utility
- Server information
- User information
- Role information
- Channel information
- Member statistics
- Bot statistics & uptime
- Ping/Latency checker
- Custom help command

### 🎮 Fun Commands
- 8ball, dice rolling, coin flip
- Polls (yes/no and multi-option)
- Random choice picker
- Meme generator
- ASCII art converter
- Text tools (reverse, emojify)
- Rating system

### 🤖 AutoMod
- Spam detection
- Link filtering
- Excessive caps detection
- Bad word filtering
- Configurable per server

### 📝 Logging System
- Member joins/leaves
- Bans/Unbans
- Message edits/deletions
- Channel create/delete
- Role create/delete
- Member updates (roles, nicknames)
- Auto-logging to dedicated channel

### 🎫 Additional Systems (Placeholders)
- Ticket system
- Economy system
- Leveling/XP system
- Music player (requires Lavalink)

## 📋 Requirements

- Python 3.8 or higher
- discord.py 2.3.2+
- See `requirements.txt` for full list

## 🚀 Installation

### 1. Clone or Download
```bash
git clone <your-repo-url>
cd discord_bot
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

Or use a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure the Bot

#### Create .env file
```bash
cp .env.example .env
```

Edit `.env` and add your bot token:
```env
DISCORD_TOKEN=your_actual_bot_token_here
```

#### Edit config.json
```json
{
    "default_prefix": "!",
    "owner_ids": [123456789012345678],
    "support_server": "https://discord.gg/yourserver",
    "status_rotation": true
}
```

### 4. Create Discord Application

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application"
3. Go to "Bot" tab and click "Add Bot"
4. Copy the bot token and add it to `.env`

#### Enable Privileged Gateway Intents
In the Bot settings, enable these intents:
- ✅ Presence Intent
- ✅ Server Members Intent  
- ✅ Message Content Intent

### 5. Invite Bot to Server

Generate an invite link with these permissions:

**Required Permissions:**
- Read Messages/View Channels
- Send Messages
- Send Messages in Threads
- Embed Links
- Attach Files
- Read Message History
- Add Reactions
- Use Slash Commands
- Manage Messages
- Manage Channels
- Manage Roles
- Kick Members
- Ban Members
- Moderate Members (Timeout)

**OAuth2 Scopes:**
- `bot`
- `applications.commands`

### 6. Run the Bot
```bash
python main.py
```

## 📖 Command Categories

### Moderation Commands
```
!kick <member> [reason]      - Kick a member
!ban <member> [reason]       - Ban a member
!unban <user_id> [reason]    - Unban a user
!warn <member> [reason]      - Warn a member
!warnings [member]           - View warnings
!clearwarns <member>         - Clear all warnings
!timeout <member> <duration> - Timeout a member
!untimeout <member>          - Remove timeout
!purge <amount>              - Delete messages
!slowmode <seconds>          - Set slowmode
!lock [channel]              - Lock a channel
!unlock [channel]            - Unlock a channel
```

### Administration Commands
```
!setprefix <prefix>          - Set custom prefix
!prefix                      - View current prefix
!setchannel <type> <channel> - Set log/welcome channel
!setwelcome <message>        - Set welcome message
!autorole <role>             - Set auto-role
!removeautorole              - Remove auto-role
!settings                    - View server settings
!resetsettings               - Reset all settings
!announce <channel> <msg>    - Send announcement
!addrole <member> <role>     - Add role to member
!removerole <member> <role>  - Remove role from member
!massrole <role>             - Add role to all members
```

### Utility Commands
```
!help [command]              - Show all commands
!ping                        - Check bot latency
!stats                       - Bot statistics
!serverinfo                  - Server information
!userinfo [member]           - User information
!avatar [member]             - Get user avatar
!roleinfo <role>             - Role information
!channelinfo [channel]       - Channel information
!members                     - Member statistics
```

### Fun Commands
```
!8ball <question>            - Ask the magic 8ball
!flip                        - Flip a coin
!roll [dice]                 - Roll dice (e.g., 2d6)
!choose <opt1 | opt2 | ...>  - Choose between options
!poll <question> <options>   - Create a poll
!yesno <question>            - Yes/no poll
!meme                        - Random meme
!ascii <text>                - ASCII art
!reverse <text>              - Reverse text
!emojify <text>              - Convert to emoji
!rate <thing>                - Rate something
```

### AutoMod Commands
```
!automod enable              - Enable AutoMod
!automod disable             - Disable AutoMod
!automod links <true/false>  - Toggle link filtering
!automod caps <true/false>   - Toggle caps filtering
!automod addword <word>      - Add filtered word
!automod removeword <word>   - Remove filtered word
!automod settings            - View AutoMod settings
```

## 🔧 Configuration

### Per-Server Settings

Each server can configure:
- Custom command prefix
- Log channel for events
- Welcome channel & message
- Auto-role for new members
- AutoMod rules
- Filtered words list

### Welcome Message Variables
- `{user}` - Mentions the new member
- `{server}` - Server name

Example: `Welcome {user} to {server}!`

## 📁 File Structure

```
discord_bot/
├── main.py                  # Bot entry point
├── config.json             # Bot configuration
├── requirements.txt        # Dependencies
├── .env                    # Environment variables (DO NOT COMMIT)
├── bot.log                 # Runtime logs
├── cogs/                   # Command modules
│   ├── moderation.py       # Moderation commands
│   ├── administration.py   # Admin commands
│   ├── utility.py          # Utility commands
│   ├── fun.py             # Fun commands
│   ├── logging.py         # Event logging
│   ├── automod.py         # Auto-moderation
│   ├── tickets.py         # Ticket system
│   ├── economy.py         # Economy system
│   ├── levels.py          # Leveling system
│   └── music.py           # Music player
├── data/                   # Data storage
│   ├── guild_settings.json # Per-guild settings
│   └── warnings.json       # Warning records
└── utils/                  # Utility modules (optional)
```

## 🔒 Security Best Practices

1. **Never commit `.env` file** - Contains sensitive tokens
2. **Use role hierarchy** - Bot role should be high in role list
3. **Limit bot permissions** - Only give necessary permissions
4. **Validate user input** - Prevent command injection
5. **Rate limiting** - Prevent API abuse
6. **Regular backups** - Backup guild settings and data

## 🚀 Production Deployment

### Using systemd (Linux)

Create `/etc/systemd/system/discordbot.service`:
```ini
[Unit]
Description=Discord Bot
After=network.target

[Service]
Type=simple
User=your_user
WorkingDirectory=/path/to/discord_bot
ExecStart=/path/to/venv/bin/python main.py
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl enable discordbot
sudo systemctl start discordbot
```

### Using Docker

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
CMD ["python", "main.py"]
```

### Using PM2 (Node.js process manager)

```bash
pm2 start main.py --name discord-bot --interpreter python3
pm2 save
pm2 startup
```

## 🔍 Monitoring & Maintenance

### View Logs
```bash
tail -f bot.log
```

### Check Bot Status
```bash
# If using systemd
sudo systemctl status discordbot

# If using PM2
pm2 status
pm2 logs discord-bot
```

### Update Bot
```bash
git pull
pip install -r requirements.txt --upgrade
# Restart the bot
```

## 🆘 Troubleshooting

### Bot not responding
- Check if bot is online in Discord
- Verify token in `.env` is correct
- Check Privileged Gateway Intents are enabled
- Check logs for errors: `tail -f bot.log`

### Commands not working
- Verify bot has permissions in the channel
- Check if custom prefix was set: `@BotName prefix`
- Ensure Message Content Intent is enabled

### Slash commands not appearing
- Wait up to 1 hour for global commands to sync
- Try kicking and re-inviting the bot
- Check bot has `applications.commands` scope

## 📊 Performance Tips

For large servers (1000+ members):
1. Use database instead of JSON files
2. Implement caching for frequently accessed data
3. Use Redis for session storage
4. Consider sharding if bot is in 2500+ servers
5. Optimize database queries
6. Use connection pooling

## 🤝 Contributing

To add new features:
1. Create new cog in `cogs/` directory
2. Follow existing cog structure
3. Use hybrid commands for both prefix and slash
4. Add proper error handling
5. Document all commands

## 📄 License

This bot is provided for educational purposes. Modify and use as needed for your server.

## 🔗 Useful Links

- [Discord.py Documentation](https://discordpy.readthedocs.io/)
- [Discord Developer Portal](https://discord.com/developers/applications)
- [Discord.py GitHub](https://github.com/Rapptz/discord.py)
- [Discord API Documentation](https://discord.com/developers/docs)

## ⚠️ Important Notes

- Keep your bot token secret
- Respect Discord's Terms of Service
- Follow Discord's API rate limits
- Test in a private server before production
- Regular backups are essential
- Monitor bot resource usage

## 🎯 Roadmap

Future features to implement:
- [ ] Ticket system with transcripts
- [ ] Full economy system
- [ ] Leveling with role rewards
- [ ] Music player with Lavalink
- [ ] Custom commands
- [ ] Reaction roles
- [ ] Giveaway system
- [ ] Starboard
- [ ] Server backups
- [ ] Dashboard (web interface)

## 💬 Support

For support:
1. Check this README
2. Review bot logs
3. Check Discord.py documentation
4. Search existing issues on GitHub
