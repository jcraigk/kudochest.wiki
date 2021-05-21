Setting up KarmaChest for your organization requires the following:
* A Slack or Discord workspace that you administrate
* A Slack or Discord App configuration (see below)
* A web server running the Ruby on Rails app (https://github.com/jcraigk/karmachest)

The web server will be running the following components. You can split these out into different servers if you wish, but for single team installations, it is not recommended.
* Postgres
* Redis
* Rails web server
* Sidekiq server
* Discord Gateway Listener (only if integrating with Discord)

First, you'll need to host the KarmaChest Ruby on Rails app. You may host it on a public server, in which case you may want to restrict logins to only those from your organization (TODO - this feature is in the works).

You may also host the Rails portion on an internal server, requiring VPN or other specialized access. The only endpoints that need to be exposed to the web are:
* Slack webhook endpoints (`https://<your-karmachest-domain/hooks/slack`) if you are integrating with Slack
* OAuth endpoints (`https://<your-karmachest-domain/oauth`) if you are supporting OAuth logins

Note that all Slack interactions occur through their REST API and webhooks, whereas most interactions for Discord are handled via Gateway (websocket) connection. So depending on your installation, you will be enabling Slack webhooks or running the Discord Gateway Listener.

Second, you'll need to setup the chat client App at the third party website:

* [[Slack App Setup]]
* [[Discord App Setup]]

After setting up the appropriate chat App, ensure you have the correct environment variables set on your web server. See https://github.com/jcraigk/karmachest#environment-variables

You may also want to adjust application settings. See https://github.com/jcraigk/karmachest#fine-tuning and https://github.com/jcraigk/karmachest#periodic-jobs