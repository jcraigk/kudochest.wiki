## General Information

Provide a name and description for the Discord App. The recommended name is "KarmaChest" but any name may be used as the bot display name is set separately (see below). The recommended description is: 

```
KarmaChest is a micro gratitude system (a "karma bot") that allows users within a guild to give each other karma points that accrue over time. A karma point typically represents a token of appreciation or recognition for a job well done. Users can view profiles, browse history, and watch leaderboards on the website or in Discord.
```

<img width="1393" alt="general_info" src="https://user-images.githubusercontent.com/104095/119029833-01037400-b95e-11eb-810b-53935990b92d.png">

## Avatar

Use the following avatar image or provide a custom one with your organization's style:

![discord_logo](https://user-images.githubusercontent.com/104095/119029967-285a4100-b95e-11eb-8414-d1e2a026df19.png)


## OAuth2

Enter the following Redirect URLs:
* `https://<your-karmachest-domain>/oauth/callback/discord`
* `https://<your-karmachest-domain>/oauth/discord_integration`

<img width="1387" alt="oauth2" src="https://user-images.githubusercontent.com/104095/119030255-7cfdbc00-b95e-11eb-889c-d8645853e502.png">


## Bot Settings

Assigned the Bot Username ("KarmaChest" is recommended).

<img width="1265" alt="bot_settings1" src="https://user-images.githubusercontent.com/104095/119030010-36a85d00-b95e-11eb-83bd-b1dd8615f217.png">

Ensure the following features are enabled:
* Public Bot
* Requires OAuth2 Code Grant
* Server Members Intent

<img width="1393" alt="bot_settings2" src="https://user-images.githubusercontent.com/104095/119030012-37d98a00-b95e-11eb-83a7-ed474f7ac588.png">
