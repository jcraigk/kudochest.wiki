A single KarmaChest server can handle multiple Slack and/or Discord teams. All teams may be associated with a single admin account or kept separate. To install the app into multiple workspaces from a single account, login to an account that is already admin for a workspace and go to "App Settings" and click the team name in the upper left, then click "Install KarmaChest" or visit `https://<your-karmachest-domain>/teams/new`. Ensure that `config.max_teams` is greater than 1 in `config/application.rb`. Alternatively, you may create a new user and then go through the installation process for each team you want to administrate. Out of the box, we assume a single team installation so `config.max_teams` is set to 1, which means after the first installation, no more installations will be allowed.

Any user who first installs KarmaChest into a given workspace (Slack or Discord) becomes the sole administrator. After signing into the website and clicking the "Add to Slack" or "Add to Discord" button, you will be redirected to the third party to confirm. If you have permission to install the app, you will be taken back to the KarmaChest website. You now have access to administration and moderation tools by clicking your profile in the upper right of the screen.

# App Settings

## Bot Presence

## Bot Responses

## Giving Karma

## Emoji

## Karma Limits

## Giving Streaks

## Schedule

## Reports

## Level Progression

## Loot Shop

## Import / Export

## Reset Karma


# Moderation

## Manage Shop

## Browse Karma

## Manage Topics

## Bonus Calculator