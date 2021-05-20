First, you'll need to host the KarmaChest Ruby on Rails app. You may host it on a public server, in which case you may want to restrict logins to only those from your organization (TODO - this feature is in the works).

You may also host the Rails portion on an internal server, requiring VPN or other specialized access. The only endpoints that need to be exposed to the web are the Slack callback endpoints (`https://<your-karmachest-domain/hooks`), assuming you are integrating with Slack, and the OAuth endpoints (`https://<your-karmachest-domain/oauth`) if you are allowing OAuth logins.

Second, you'll need to setup the chat client App at the third party website:

* [[Slack App Setup]]
* [[Discord App Setup]]
