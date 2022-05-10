# **Welcome to the Suta Wiki!**

<img src="https://github.com/DuroCodes/Suta/blob/master/assets/logo.png" width=50%></img>

<img src="https://github.com/DuroCodes/Suta/blob/master/assets/badge.svg"></img>

## **Commands:**

**Utility:** 🛠

- Ping - `/ping`
  - View ping between the bot and the servers.
- Info - `/info`
  - View information about the bot, including server info.
- Eval - `/eval <code>`
  - Run the code provided.

**Tickets:** 🎟

- **Settings** ⚙️
  - Customize the ticket system.
  - Usage: `/settings <subcommand>`
  - Subcommands:
    - `/settings category <category>` - Set the category for tickets.
    - `/settings admin-role <role>` - Set the administrator role for tickets.
    - `/settings support-role <role>` - Set the support role for tickets.
    - `/settings menu <settings>` - Customize the ticket creation menu.
    - `/settings logs <settings>` - Customize the logging system.
    - `/settings transcripts <enabled>` - Enable/disable transcripts.
- **Ticket** 📥
  - Commands used for tickets.
  - Usage: `/ticket <subcommand>`
  - Subcommands:
    - `/ticket menu` - Create the ticket menu.
    - `/ticket claim` - Claim a ticket.
    - `/ticket unclaim` - Unclaim a ticket.
    - `/ticket close` - Close a ticket.
    - `/ticket add <user>` - Add a user to a ticket.
    - `/ticket remove <user>` - Remove a user from a ticket.
    - `/ticket rename <name>` - Rename the ticket channel.
- **Category** 📦
  - Customize the categories for tickets.
  - Usage: `/category <subcommand>`
  - Subcommands:
    - `/category list` - List all current categories.
    - `/category add <settings>` - Add a category to the ticket system.
    - `/category edit <name> <settings>` - Edit a category.
    - `/category remove <name>` - Remove a category.
  - *You can ping the user by using `{user}` inside of the `embed-desc` or `embed-message` options!*

## **Self Hosting**

- Run `git clone https://github.com/DuroCodes/Suta` to create a copy of the repository.
- Rename the `.env.example` to `.env` and fill in your variables.
- Run `npm i` to install npm dependencies.
- Run your code with `tsc && ts-node src/main.ts` or `tsc && node dist/main.js`.
