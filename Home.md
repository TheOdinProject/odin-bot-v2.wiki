Welcome to the odin-bot-v2 wiki! This bot is used in our Discord server and serves as a way to help users quickly access information, award one another points, and get engaged with the community and open-source contributions. Please read the sidebar for important guides and links. We abide by a [Code of Conduct.](https://github.com/TheOdinProject/.github/blob/main/CODE_OF_CONDUCT.md)

[Getting Started](https://github.com/TheOdinProject/odin-bot-v2/wiki/Getting-Started)

# FAQ

## How do I add a new command? 
Check out our [Commands Guide](https://github.com/TheOdinProject/odin-bot-v2/wiki/Commands). Keep in mind, adding a new command should be discussed either in the server, in the #discord-suggestions channel, or via an [Issue](https://github.com/TheOdinProject/odin-bot-v2/issues/new). **Do not submit PR's without being assigned to work on them by a Maintainer.**

## Do I need to test all new commands to contribute? 
Since most new commands now will be slash commands, we no longer require tests for all of them as things like discord.js' `SlashCommandBuilder` and `EmbedBuilder` have already been tested in their library. If a new slash command requires additional custom logic such as a custom service, that service will need tests.

## How do I merge my changes into your repository? 
[Creating a Pull Request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)

## I changed the output of a non-slash ('Legacy' or '!') command and now the snapshot tests fail, what do I do?
You can run `npm test <file>.js -- -u` to update the snapshot test for your command. Please verify that the output matches your expected output. 
