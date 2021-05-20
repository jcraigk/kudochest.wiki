The following App Manifest (BETA) may be used to speed up Slack App configuration.

```
_metadata:
  major_version: 1
  minor_version: 1
display_information:
  name: KarmaChestDev
  description: Team engagement through micro gratitude
  background_color: "#3491c7"
features:
  app_home:
    home_tab_enabled: false
    messages_tab_enabled: true
    messages_tab_read_only_enabled: false
  bot_user:
    display_name: KarmaChest
    always_online: true
  shortcuts:
    - name: User ++
      type: message
      callback_id: reply_tip
      description: Give 1 karma to the author of the message
  slash_commands:
    - command: /karma
      url: https://<your-karmachest-domain>/hooks/slack/command
      description: Interact with KarmaChest
      usage_hint: "[help]"
      should_escape: true
oauth_config:
  redirect_urls:
    - https://<your-karmachest-domain>/oauth/slack_integration
    - https://<your-karmachest-domain>/oauth/callback/slack
  scopes:
    user:
      - identity.basic
      - identity.email
    bot:
      - app_mentions:read
      - channels:history
      - channels:join
      - channels:read
      - chat:write
      - commands
      - emoji:read
      - groups:history
      - groups:read
      - im:history
      - im:read
      - im:write
      - mpim:history
      - mpim:read
      - reactions:read
      - team:read
      - usergroups:read
      - users.profile:read
      - users:read
      - files:write
settings:
  event_subscriptions:
    request_url: https://<your-karmachest-domain>/hooks/slack/event
    bot_events:
      - app_home_opened
      - app_uninstalled
      - channel_archive
      - channel_created
      - channel_deleted
      - channel_rename
      - channel_unarchive
      - message.channels
      - message.groups
      - message.im
      - reaction_added
      - reaction_removed
      - subteam_created
      - subteam_members_changed
      - subteam_updated
      - team_join
      - team_rename
      - user_change
  interactivity:
    is_enabled: true
    request_url: https://<your-karmachest-domain>/hooks/slack/action
    message_menu_options_url: https://<your-karmachest-domain>/hooks/slack/options
  org_deploy_enabled: false
  socket_mode_enabled: false
  is_hosted: false
```