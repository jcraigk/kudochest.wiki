## Components

Setting up KarmaChest for your organization requires the following:
* A Slack or Discord workspace where you have permission to install apps
* A Slack or Discord App to act as the bot
* A web server running the Ruby on Rails app and dependencies (https://github.com/jcraigk/karmachest)


## Chat App

First, you'll need to setup the chat client App at their website:

* [[Slack App Setup]]
* [[Discord App Setup]]


## Web Server

The web server will be running the following components. You can split these out into different servers if you wish, but for single team installations, it is not recommended.
* Postgres
* Redis
* Rails web server
* Sidekiq server
* Discord Gateway Listener (only if integrating with Discord)

First, you'll need to host the KarmaChest Ruby on Rails app. You may host it on a public server, in which case you may want to restrict logins to only those from your organization (TODO - this feature is in the works https://github.com/jcraigk/karmachest/issues/1).

The KarmaChest server can handle multiple teams across multiple chat clients, but by default it assumes a single team installation. If you want to allow more than one installation, change `config.max_teams` in `config/application.rb (TODO - https://github.com/jcraigk/karmachest/issues/1). This is a "first come first serve" configuration so as long as you are the first user to login to the website and install the app in your workspace, all other users who login will not be presented with the option to install.

You may also host the Rails portion on an internal server, requiring VPN or other network-based access. The only endpoints that need to be exposed to the web are:
* Slack webhook endpoints (`https://<your-karmachest-domain/hooks/slack`) if you are integrating with Slack
* OAuth endpoints (`https://<your-karmachest-domain/oauth`) if you are supporting OAuth logins

Note that all Slack interactions occur through their REST API and webhooks, whereas most interactions for Discord are handled via WebSocket connection. So depending on your use case, you will be enabling Slack webhooks or running the Discord Gateway Listener. For multi-team installations, you may use both.


## Server Configuration

After setting up the appropriate chat App(s), ensure you have the correct environment variables set on your server. See https://github.com/jcraigk/karmachest#environment-variables

You may also want to adjust application settings based on you organizational preferences. See https://github.com/jcraigk/karmachest#fine-tuning and https://github.com/jcraigk/karmachest#periodic-jobs


## App Settings

Once the server is running, login and click the "Add to Slack" or "Add to Discord" button. After confirming the installation and being redirected to the website, you are now the sole administrator of the app. Click your email address in the upper right and select "App Settings". From here you can control various aspects of the user experience.

For a detailed guide, see [[Administration]].

Just like any other user, you may use the `connect` command to connect your profile so that your dashboard displays your progress.

If you want to install the app in multiple workspaces under the same admin login, go to "App Settings" and click the team name in the upper left, then click "Install KarmaChest" or visit `https://<your-karmachest-domain>/teams/new`. Ensure that `config.max_teams` is greater than 1 in `config/application.rb`.


## Onboarding

After installing and configuring the app, you'll likely want to let your users know about it and encourage them to use the website to view their progress. See [[Onboarding]] for helpful materials.