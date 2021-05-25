# Accounts vs Teams

A single KarmaChest server can handle multiple Slack/Discord teams. All teams may be associated with a single admin account or kept separate. To install the app into multiple workspaces from a single account, login to an account that is already admin for a workspace and go to "App Settings" and click the team name in the upper left, then click "Install KarmaChest" or visit `https://<your-karmachest-domain>/teams/new`. Ensure that `config.max_teams` is greater than 1 in `config/application.rb`. Alternatively, you may create a new user and then go through the installation process for each team you want to administrate.

Any user who first installs KarmaChest into a given workspace (Slack or Discord) becomes the sole administrator. After signing into the website and clicking the "Add to Slack" or "Add to Discord" button, you will be redirected to the third party to confirm. If you have permission to install the app, you will be redirected to your web server. You now have access to administration and moderation tools.

# App Settings

To change app settings in real time for a given workspace, click on your email address in the upper right of the screen and select "App Settings". The currently selected team will be displayed on the left above the navigation tabs. Click on a tab to view its contents.

Within each tab, you can hover over the question mark icons to receive more detail about each setting.

## Bot Presence

<img width="1375" alt="bot_presence" src="https://user-images.githubusercontent.com/104095/119176117-8bf87300-ba1f-11eb-9ac9-7a0c6fe9f68e.png">


## Bot Responses
<img width="1370" alt="bot_responses" src="https://user-images.githubusercontent.com/104095/119176119-8d29a000-ba1f-11eb-95fe-9b7537189e61.png">

## Giving Karma

<img width="1373" alt="giving_karma" src="https://user-images.githubusercontent.com/104095/119176123-8dc23680-ba1f-11eb-9bb8-f857658eee93.png">

## Emoji

<img width="1373" alt="emoji" src="https://user-images.githubusercontent.com/104095/119176126-8e5acd00-ba1f-11eb-956b-a20b86044905.png">

## Karma Limits

<img width="1372" alt="karma_limits" src="https://user-images.githubusercontent.com/104095/119176129-8ef36380-ba1f-11eb-9e96-4ba3fbb92678.png">

## Reset Karma

<img width="1362" alt="reset_karma" src="https://user-images.githubusercontent.com/104095/119176146-931f8100-ba1f-11eb-9234-6c04814c2ea6.png">

## Import Karma

<img width="1367" alt="import_export" src="https://user-images.githubusercontent.com/104095/119176151-9450ae00-ba1f-11eb-9636-ed926479898c.png">

## Loot Shop

<img width="1378" alt="loot_shop" src="https://user-images.githubusercontent.com/104095/119176152-94e94480-ba1f-11eb-8907-590a38c632a6.png">

## Level Progression

<img width="1378" alt="level_progression" src="https://user-images.githubusercontent.com/104095/119176154-9581db00-ba1f-11eb-93c1-5fccb522f5d6.png">

## Reports

<img width="1368" alt="reports" src="https://user-images.githubusercontent.com/104095/119176156-9581db00-ba1f-11eb-9330-9b0ff6032d49.png">

## Schedule

<img width="1369" alt="schedule" src="https://user-images.githubusercontent.com/104095/119176157-961a7180-ba1f-11eb-80b1-ed61f4d4a501.png">

## Giving Streaks

<img width="1372" alt="giving_streaks" src="https://user-images.githubusercontent.com/104095/119176158-96b30800-ba1f-11eb-8bfa-b698fc0fdd75.png">



## Bot Presence

<img width="1375" alt="bot_presence" src="https://user-images.githubusercontent.com/104095/119176031-7125fe80-ba1f-11eb-8f17-726eefbc6c91.png">


## Bot Responses

<img width="1370" alt="bot_responses" src="https://user-images.githubusercontent.com/104095/119176058-7aaf6680-ba1f-11eb-8549-ae8fb3c79004.png">


# Moderation

## Browse Karma

All karma can be browsed, searched, and deleted by the administrator. 

<img width="1366" alt="Screen Shot 2021-05-25 at 3 02 33 PM" src="https://user-images.githubusercontent.com/104095/119574928-12d48500-bd6b-11eb-92ae-c783cf6ea9c8.png">

## Manage Shop


Loot can be added and edited on the Manage Loot tab.

<img width="1263" alt="Screen Shot 2021-05-25 at 3 10 18 PM" src="https://user-images.githubusercontent.com/104095/119575095-5af3a780-bd6b-11eb-88d1-b76baf71de6f.png">
<img width="1238" alt="Screen Shot 2021-05-25 at 3 13 14 PM" src="https://user-images.githubusercontent.com/104095/119575331-be7dd500-bd6b-11eb-9d29-72948fa0e961.png">

Claims can be viewed and fulfilled on the Manage Claims tab.

<img width="1258" alt="Screen Shot 2021-05-25 at 3 10 26 PM" src="https://user-images.githubusercontent.com/104095/119575151-6fd03b00-bd6b-11eb-82fd-683affceb7b4.png">
<img width="1240" alt="Screen Shot 2021-05-25 at 3 13 45 PM" src="https://user-images.githubusercontent.com/104095/119575369-d0f80e80-bd6b-11eb-99c1-908fe0ec212f.png">


## Manage Topics

Topics can be browsed, searched, filtered, created, edited, and deleted.

<img width="1242" alt="Screen Shot 2021-05-25 at 3 11 41 PM" src="https://user-images.githubusercontent.com/104095/119575253-98f0cb80-bd6b-11eb-8764-356cbbf124ea.png">
<img width="1240" alt="Screen Shot 2021-05-25 at 3 12 40 PM" src="https://user-images.githubusercontent.com/104095/119575292-aad26e80-bd6b-11eb-99ab-8705210d1c4c.png">


## Bonus Calculator

The Bonus Calculator can produce an Excel spreadsheet that is useful for calculating salary bonuses based on karma.

<img width="1236" alt="Screen Shot 2021-05-25 at 3 14 17 PM" src="https://user-images.githubusercontent.com/104095/119575427-e53c0b80-bd6b-11eb-8a49-864c83aa3c01.png">
