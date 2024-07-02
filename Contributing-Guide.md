1. [Find an issue](https://github.com/TheOdinProject/odin-bot-v2/issues) that you would like to to work on. Please comment on the issue and wait to be assigned before working on it.

1. Clone the bot and set it up 
   - Read [this guide about getting started](https://github.com/TheOdinProject/odin-bot-v2/wiki/Getting-Started) for instructions

1. Before you start working on your issue create a branch with the following naming conventions:
   If it's a new command:

   ```bash
   git checkout -b feature/new-command-name
   ```

   If it's an update of an existing command:

   ```bash
   git checkout -b command-name/new-addition-name
   ```

   If it's a typo, grammar, or functionality fix:

   ```bash
   git checkout -b fix/what-you-fixed
   ```

1. When you have finished, lint and format your file(s) with the following commands:

   ```bash
   npm run eslint
   ```

   Then once any errors have been resolved, format with:

   ```bash
   npm run format -- <path to file>
   ```

1. When lint checks are successful, you have formatted your file(s) and are ready to submit a pull request:

   Push your branch to your fork:

   ```bash
   git push origin <your branch name here>
   ```

1. Create a pull request.
   - Go to your fork on Github after you have pushed up your branch. A new button should be visible near the top of the page. It will allow you to create a pull request to the original Odin Project repository.
   - Please link to the issue your pull request in the sidebar of the PR or write "closes #<issue number>" in the body of your pull request.

## Need Help with Anything Here?

Please let us know if you require any help doing any of the steps in this guide by commenting in the appropriate issue or pull request.