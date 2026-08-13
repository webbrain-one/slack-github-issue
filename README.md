# slack-github-issue
Code for Slack bot to auto comment the issue information for a specific repository when a user types the issue number.

Makes use of [node-slack-client](https://github.com/slackhq/node-slack-client).

<img src="https://raw.githubusercontent.com/augbog/slack-github-issue/master/Slack-Github-Bot.png" alt="Slack Github Bot" />

## How to run
1. Clone repo into your local machine (`https://github.com/augbog/slack-github-issue.git`)
2. Navigate to folder (`cd slack-github-issue`)
3. Run `npm install`
4. Go to `index.js` and update `BOT_TOKEN`, `REPO_OWNER`, and `REPO_NAME`
5. Run `node index.js`

## Raspberry Pi Setup
For a complete guide on setting up this bot on a Raspberry Pi, check out the documentation in this [similar Slack app](https://github.com/augbog/slack-soundcloud-pulse).

To run the bot on a Pi and keep it alive after disconnecting:
1. Install Node.js and npm on your Pi.
2. Clone this repo, run `npm install`, and update the configuration in `index.js`.
3. Start the bot using `screen` or `tmux` (e.g., `screen -d -m -S slack-bot node index.js`), or set it up as a background service to run on boot.
