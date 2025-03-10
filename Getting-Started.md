## Initial Setup

1. Fork this repository and use the `git clone` command in your terminal to clone it to your machine
1. `cd` into the cloned repository and run `npm install` to install the dependencies
1. create a new `.env` file in the repository with the command `touch .env`

You will need to enter a few things in the `.env` file. You can find an example file called `.env.sample` of which you can copy the entire contents into your newly generated `.env` file.
At a minimum, you must provide tokens for the items below. We'll explain how to retrieve those in the next sections. 

- `DISCORD_API_KEY` 
- `DISCORD_CLIENT_ID`
- `DISCORD_GUILD_ID` 

Leaving the other items as they are with their `xxxxx`'s or `''` will not cause issues.

## Install Redis

If you already have Redis installed, you can skip this section.

1. Go to https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/
1. Follow the installation instructions for your OS to install Redis.
1. Be sure to start the Redis service before starting Odin-Bot locally.

## Getting Your Discord API Key

1. Go to https://discord.com/developers/applications
1. Click on `New Application`
1. Give the bot a name and click `Create`. Try to make it unique since Discord may not allow a name if it has too many users with that same name.

   You'll now be taken to the bot's "General Information" page. When visiting the Developer Portal at a later time, you can reach the bot options through `Applications` and selecting your bot.

1. In the bot's menu, select `Bot`
1. Click on `Reset Token` and copy the output. You may need to enter your 2FA code at this point
1. Paste the copied token after `DISCORD_API_KEY=` in your `.env` file inside of the quotes

## Getting the Discord Client ID

1. In the Discord Developer Portal with your bot selected, Navigate to menu item `OAuth2` 
1. Copy the `Client ID` as shown
1. Paste the copied ID after `DISCORD_CLIENT_ID=` in your `.env` file inside of the quotes

## Getting the Discord Guild ID

1. Open Discord
1. Right-click your server to which you will later invite the bot
1. Click `Copy Server ID`. Note that Developer mode has to be turned on for this in Discord `Advanced` profile settings
1. Paste the copied ID after `DISCORD_GUILD_ID=` in your `.env` file inside of the quotes

## Adjust the Bot Settings

1. In the Discord Developer Portal with your bot selected, Navigate to menu item `Bot`
1. In the section `Privileged Gateway Intents` turn on `Server Members Intent` and `Message Content Intent` and save these settings
1. Click on the `OAuth2` menu item and then on `URL Generator` 
1. In the `Scopes` section, select `bot`
1. In the `Bot Permissions` section select at least: 
    - `Read Message History`
    - `View Channels`
    - `Send Messages`
    - `Manage Messages`
    - `Embed Links`
1. Copy the generated URL for use in the next section

## Invite the Bot to Your Server and Run it Locally

1. Open the previously generated URL in your browser
1. Select your personal server in the dropdown and click `Continue` for the bot to be added and to show up in your member list
1. In your terminal, navigate to the cloned repository and run `npm start`. Note: If you are actively developing a command, feel free to run `npm run dev` and `nodemon` will listen for changes and restart the bot for you.


At this point your cloned version of Odin Bot should come online and its commands should work!