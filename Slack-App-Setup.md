To integrate KarmaChest with Slack, first you need a workspace where you have permission to install apps. You also need a dedicated Slack App, which can be setup by visiting [the Slack website](https://api.slack.com/apps). Click "Create New App" and use the following guide to configure it.

## App Manifest

To speed up app configuration, you can use the [[Slack App Manifest]]. Make sure you replace `<your-karmachest-domain>` with the appropriate value before importing.

The following instructions should produce the same result by editing app configuration manually.

## Basic Info

First you'll want to setup the name of the app. You can provide anything you want, but `KarmaChest` is recommended. You can set the bot display name separately (see below) so don't worry if that name is not available. Enter a description such as `Team engagement through micro gratitude`. Select a color - the recommended default is blue (`#3491c7`).

<img width="711" alt="display_info" src="https://user-images.githubusercontent.com/104095/118978573-5aeb4600-b92c-11eb-9d30-ae6dcf77c39a.png">


## Avatar

Use the following avatar image or provide a custom one with your organization's style:

![logo_blue](https://user-images.githubusercontent.com/104095/118978398-22e40300-b92c-11eb-82f5-f95a2c7e21cc.png)


## App Home

Under the "App Home" tab, ensure the following is enabled:

* Always Show My Bot as Online


## App Display Name

You can name your bot separately from the app. Go to "App Home" and click "Edit" next to "App Display Name". Set the bot name to "KarmaChest" and the Default Name to "karmachest".

<img width="541" alt="app_display_name" src="https://user-images.githubusercontent.com/104095/119153228-e97fc600-ba05-11eb-94cf-5c2c7d39cb2d.png">


## Show Tabs

Ensure "Home Tab" is disabled. Enable "Message Tab" and allow users to send Slash commands from there.

<img width="609" alt="show_tabs" src="https://user-images.githubusercontent.com/104095/118979732-a3573380-b92d-11eb-9479-a55f8d6dfb61.png">


## Shortcuts

To enable the `User ++` context action, enter it with `reply_tip` Callback ID. Description should be `Give 1 karma to the author of the message`.

<img width="611" alt="shortcuts" src="https://user-images.githubusercontent.com/104095/118979995-e5807500-b92d-11eb-8bca-283bb695b683.png">
<img width="1059" alt="shortcuts2" src="https://user-images.githubusercontent.com/104095/118980260-2a0c1080-b92e-11eb-904b-e8d2624263ec.png">


## Event Subscriptions

Enter the Request URL as `https://<your-karmachest-domain>/hooks/slack/event`.

For the initial setup, you'll need to respond with the appropriate challenge response. Uncomment `before_action :verify_challenge_param` in https://github.com/jcraigk/karmachest/blob/master/app/controllers/hooks/slack/base_controller.rb#L6 to complete this setup. Once the verification is complete, you must re-comment the `:verify_challenge_param` action. (TODO: https://github.com/jcraigk/karmachest/issues/2)

<img width="984" alt="event_subscriptions" src="https://user-images.githubusercontent.com/104095/118973923-0f826900-b927-11eb-8b74-c9af11934246.png">

Subscribe to the following Bot Events:
* app_home_opened
* app_uninstalled
* channel_archive
* channel_created
* channel_deleted
* channel_rename
* channel_unarchive
* message.channels
* message.groups
* message.im
* reaction_added
* reaction_removed
* subteam_created
* subteam_members_changed
* subteam_updated
* team_join
* team_rename
* user_change

<img width="646" alt="bot_events1" src="https://user-images.githubusercontent.com/104095/119155160-b9392700-ba07-11eb-870d-246e3854145e.png">
<img width="716" alt="bot_events2" src="https://user-images.githubusercontent.com/104095/118973886-05f90100-b927-11eb-8394-a478240197e7.png">


## Interactivity & Shortcuts

Enter the Request URL as `https://<your-karmachest-domain>/hooks/slack/action`.

<img width="993" alt="interactivity" src="https://user-images.githubusercontent.com/104095/118973979-1dd08500-b927-11eb-9dee-8a1888554cbf.png">


## Redirect URLs

Add the following Redirect URLs:

* `https://<your-karmachest-domain>/oauth/slack_integration`
* `https://<your-karmachest-domain>/oauth/callback/slack`

<img width="1001" alt="redirect_urls" src="https://user-images.githubusercontent.com/104095/118974006-27f28380-b927-11eb-8f10-cd926313298c.png">


## Scopes

Ensure the following OAuth Scopes are enabled:
* channels:history
* channels:join
* channels:read
* chat:write
* commands
* emoji:read
* groups:history
* im:history
* im:read
* im:write
* mpim:history
* mpim:read
* reactions:read
* team:read
* usergroups:read
* users.profile:read
* users:read

<img width="728" alt="scopes1" src="https://user-images.githubusercontent.com/104095/118974037-33de4580-b927-11eb-8d9d-c175e865ae05.png">
<img width="721" alt="scopes2" src="https://user-images.githubusercontent.com/104095/118974040-350f7280-b927-11eb-9f0e-46d8053d95ab.png">
<img width="731" alt="scopes3" src="https://user-images.githubusercontent.com/104095/118974042-35a80900-b927-11eb-8970-769d35714de3.png">


## Select Menus

Enter the following Options Load URL: `https://<your-karmachest-domain>/hooks/slack/options`

<img width="997" alt="select_menus" src="https://user-images.githubusercontent.com/104095/118974071-3fca0780-b927-11eb-97d4-75b8af6667a1.png">


## Slash Commands

You may provide any slash command but `/karma` is recommended. Make sure `config.base_command` matches this value in `config/application.rb` (omit the leading slash).

<img width="986" alt="slash_commands" src="https://user-images.githubusercontent.com/104095/118974099-49536f80-b927-11eb-91ce-e1b36e1f80d7.png">
<img width="536" alt="edit_command" src="https://user-images.githubusercontent.com/104095/118981047-c7674480-b92e-11eb-9923-d06b74920a0d.png">


## User Token Scopes

Add the following User Token Scopes to enable Slack OAuth logins:
* identity.basic
* identity.email

Note that logging into the KarmaChest website using Slack OAuth does not automatically associate the user profile. It is the same as logging in with any other OAuth provider in that the user must use the `connect` command to associate their Slack profile with their web login after they authenticate.

<img width="736" alt="user_token_scopes" src="https://user-images.githubusercontent.com/104095/118974136-540e0480-b927-11eb-8298-93b9ee24137b.png">
