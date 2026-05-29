Welcome to **Invites Rewards** plugin's WiKi page.

# Installation

Download the plugin from [Modrinth](https://modrinth.com/plugin/invitesrewards) and Put it in your server's `plugins` folder.
Then restart the server.
Note that if you use **PlugManX** or **any similar plugins** to force load/unload the plugin, the plugin **might not work properly**

# Discord Bot Setup

The main part of the setup is to set the Discord Bot up. It's extremely easy.

First of all, Create a new Application from [Discord Developer Portal](https://discord.com/developers/applications).
Then you can customize the bot appearance (such as profile picture, username) as you want.

After creatiing the bot, go to the Bot tab. Inside the Bot tab, make your bot **private**.
Then, make sure to enable
- Presence Intent
- Server Members Intent
- Message Content Intent

Then **reset** and **copy** the **bot token**. *it might ask password for verification*
Now paste your bot token inside the `bot-token` field at line `14`.
Make sure there is no extra space/characters in the bot token.

Now let's add your bot to your discord server.
Go to the **General Information** tab in (Discord Developer Portal)[https://discord.com/developers/applications]
Copy the Application ID.

Now replace `APP_ID` with your actual `APP_ID` from here

`https://discord.com/oauth2/authorize?client_id=APP_ID&permissions=32&redirect_uri=https%3A%2F%2Fdiscord.gg%2FfSrNm8RbZ&integration_type=0&scope=bot`

Then copy the URL and open it up in a browser. Then simply add your bot from the browser.

Now just reload your plugin by running
`/ir reload`
It currently uses java's default logger so you might see a warning about it. Just Ignore it.

Now you're all set up! Enjoy using Invites Rewards Plugin. Join [my discord server](https://discord.notnawfas.qzz.io) to report any bugs or any help.
_ _
_ _
_ _
© Copyright 2026 NotNawfas. All rights reserved.
**Redistribution** is strictly prohibted.