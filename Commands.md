# Registering Commands

Almost all of our commands and any new commands made should be slash commands. These slash commands can be found in the [`bot-commands/slash`](https://github.com/TheOdinProject/odin-bot-v2/tree/main/bot-commands/slash) directory. We do have a small number of legacy non-slash commands in the [`bot-commands/slash-with-inline`](https://github.com/TheOdinProject/odin-bot-v2/tree/main/bot-commands/slash-with-inline) directory. Going forward, slash commands are desired.

The basic template for a slash commands is as follows. You can learn more about [how to create slash commands](https://discordjs.guide/creating-your-bot/slash-commands.html#individual-command-files) in the discord.js guides. If you want a command to reply with an embed, you can create embeds using the [EmbedBuilder](https://discordjs.guide/popular-topics/embeds.html#embeds).

```javascript
const { SlashCommandBuilder } = require('discord.js');

module.exports = {
  data: new SlashCommandBuilder()
    .setName() // pass in the name of the command
    .setDescription(), // pass in the description that will show
    // additional command options can be set here
  execute: async (interaction) => {
    // additional interaction logic goes here

    await interaction.reply(); // pass in the details of the bot reply
  },
};
```

Slash commands are automatically updated and deployed when the bot initialises, as `index.js` automatically runs our deploy script from `bin/deploy-commands.js`. Therefore, you do not need to manually deploy after creating or updating any slash commands. You just need to start or restart the bot.

More information about the discord.js API, such as the [interaction parameter](https://discord.js.org/docs/packages/discord.js/main/ChatInputCommandInteraction:Class), can be found in the [discord.js documentation](https://discord.js.org/docs/packages/discord.js/main).

Currently, we are using discord.js v14.
