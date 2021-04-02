Welcome to the odin-bot-v2 wiki! This bot is used in our Discord server and serves as a way to help users quickly access information, award one another points, and get engaged with the community and open-source contributions. Please read the sidebar for important guides and links. We abide by a [Code of Conduct.](https://github.com/TheOdinProject/theodinproject/blob/master/doc/code_of_conduct.md)

[Getting Started](https://github.com/TheOdinProject/odin-bot-v2/wiki/Getting-Started)

# FAQ

## How do I add a new command? 
Check out our [Commands Guide](https://github.com/TheOdinProject/odin-bot-v2/wiki/Commands). Keep in mind, adding a new command should be discussed either in the server, in the #contributions-bugs-suggestions channel, or via an [Issue](https://github.com/TheOdinProject/odin-bot-v2/issues/new). 

## Do I need to test all new commands to contribute? 
Yes, you do need to test commands to contribute to the bot. We want to make sure everything is working as it should.

## How do I merge my changes into your repository? 
[Creating a Pull Request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)

## I changed the output of a command and now the snapshot tests fail, what do I do?
You can run `npm test <file>.js -- -u` to update the snapshot test for your command. Please verify that the output matches your expected output. 
