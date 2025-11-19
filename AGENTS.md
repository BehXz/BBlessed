# AGENTS.md - Project Development Log

## Project Overview
**BBlessed** is a Discord bot for sales tracking and financial reporting, built with Discord.js v14 and SQLite database integration. The bot provides interactive buttons for registering sales and generates comprehensive sales reports with vendor rankings.

## Technology Stack
- **Runtime**: Node.js
- **Discord API**: Discord.js v14.0.0
- **Database**: SQLite3 (better-sqlite3 v8.0.0)
- **Configuration**: dotenv v16.6.1

## Core Features

### 1. Financial Registration System
- Interactive button-based interface for registering sales
- Permission-restricted setup command (`/setup-financeiro`)
- Real-time sales tracking in SQLite database

### 2. Sales Reporting
- Dynamic report generation with `/relatorio` command
- Configurable time period (default: 7 days)
- Sales ranking by vendor
- Total revenue tracking (weekly and all-time)
- Embedded Discord messages with formatted data

### 3. Database Structure
- SQLite database (`sales.db`)
- Sales tracking with timestamps
- Vendor attribution
- Value/amount tracking

## Project Structure
```
BBlessed/
├── commands/
│   ├── relatorio.js           # Sales report command
│   ├── setup-financeiro.js    # Financial panel setup
│   └── setup.js               # General setup
├── utils/
│   ├── db.js                  # Database utilities
│   └── helpers.js             # Helper functions
├── index.js                   # Bot entry point
├── deploy-commands.js         # Discord command deployment
├── sales.db                   # SQLite database
└── package.json               # Dependencies
```

## Key Commits

### Initial Setup (October 8, 2025)
- **Commit**: `342c676` - "Update .env"
- **Author**: BehXz
- **Changes**:
  - Initial project structure created
  - Discord.js v14 integration
  - SQLite database implementation
  - Command system architecture
  - Environment configuration setup
  - Node dependencies installation

## Commands Overview

### `/setup-financeiro`
- **Purpose**: Creates financial registration panel in current channel
- **Permissions**: Manage Guild (staff only)
- **Output**: Interactive button for registering sales

### `/relatorio`
- **Purpose**: Generates sales reports with analytics
- **Options**: 
  - `dias` (optional): Number of days for report period (default: 7)
- **Features**:
  - Weekly revenue totals
  - All-time revenue tracking
  - Sales count (weekly/total)
  - Top 5 vendor ranking
  - Embedded Discord messages with timestamps

## Bot Configuration

### Required Intents
- `Guilds`: Server information access
- `GuildMessages`: Message handling
- `MessageContent`: Content reading

### Partials
- `Channel`: Partial channel support for DMs and threads

## Database Schema

### Sales Table
```sql
CREATE TABLE sales (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  vendedor TEXT NOT NULL,
  valor REAL NOT NULL,
  timestamp INTEGER NOT NULL
)
```

## Development Insights

### Architecture Decisions
1. **Command System**: Modular command structure using Discord.js Collection
2. **Database**: better-sqlite3 chosen for synchronous operations and performance
3. **Error Handling**: Comprehensive try-catch blocks with user-friendly error messages
4. **Deferred Replies**: Used for long-running operations to prevent timeout

### Code Quality
- Error logging to console for debugging
- Input validation on commands
- Permission checks for administrative features
- Ephemeral messages for setup confirmations

## Notable Implementation Details

### Sales Tracking
- Timestamps stored in Unix milliseconds format
- Flexible time-range filtering
- Aggregate functions for totals and counts

### Vendor Ranking System
- Dynamic ranking based on sales volume
- Top 5 display limit
- Formatted currency output (R$ Brazilian Real)

### Interaction Handling
- Deferred reply pattern for report generation
- Button interaction support (planned/implemented)
- Slash command registration via deploy script

## Future Enhancement Opportunities
1. Individual vendor statistics
2. Export reports to CSV/Excel
3. Sales goal tracking
4. Multi-server support
5. Advanced filtering (by product, category, etc.)
6. Role-based access control for reports
7. Scheduled automated reports
8. Chart/graph generation

## Installation & Deployment

### Prerequisites
- Node.js (v16.9.0 or higher)
- Discord Bot Token
- Discord Application ID

### Setup Steps
1. Clone repository
2. Install dependencies: `npm install`
3. Configure `.env` with bot credentials
4. Deploy commands: `npm run deploy`
5. Start bot: `npm start`

### Environment Variables
- `DISCORD_TOKEN`: Bot authentication token
- `CLIENT_ID`: Discord application ID
- `GUILD_ID`: Server ID for command deployment

## Maintenance Notes

### Database Considerations
- Regular backups of `sales.db` recommended
- Consider migration strategy for production
- Monitor database size for scaling needs

### Command Registration
- Use `deploy-commands.js` after command structure changes
- Global vs guild-specific command deployment options available

## Version History
- **v1.0.0** (October 8, 2025): Initial release
  - Core sales tracking functionality
  - Report generation system
  - Command infrastructure

---

**Last Updated**: November 19, 2025
**Status**: Active Development
**Primary Maintainer**: BehXz
**License**: Not specified

## Project Goals
The BBlessed bot aims to provide a simple, effective sales tracking solution for Discord communities, particularly focused on teams that need real-time sales monitoring and vendor performance analytics.
