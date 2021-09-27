When testing KudoChest features, ensure that the bot response is in the correct channel/context and that its content is correct. Also, verify that the web profile for affected users are correct.

The following checklist can be used during development or installation to check that the system is working as expected.

## User Stories

### Chat workspace installation

* Login to website (initial login should be admin)
* Install using the Add to Slack or Add to Discord button


### Admin

* Import kudos via CSV
* Join New Public Channels (Click the button after testing)
* Fast Ack enabled vs disabled (Slack only)
* Log Channel
* Leveling values
* Browse kudos
* Delete kudos
* Loot Shop items
* Topics


### Accounts
* Sign up using each enabled method (OAuth providers, email)
* Ensure email confirmation works
* Ensure password reset works


### Web Profiles

* In chat, enter `@KudoChest connect` and click on the link
* Sign up / login
* Verify profile looks correct on dashboard
  * Avatar Image
  * Name (display name / real name)
  * Title
  * Total Kudos (given / received)
  * Level
  * Giving Streak
* Verify leaderboard looks correct on dashboard
  * Team avatar
  * Total kudos
  * Leaderboard contents are contextual based on user
  * Leaderboard paging
* Verify kudos history looks correct on dashboard
  * Graph
  * Table
* Change your title in Slack, it should change on the web profile as well
* Test layout on desktop and mobile


## Preferences
* Ensure `/kudos preferences` dialog works (Slack only)
* Ensure `/profile-settings` works on the website
* Verify announcement settings work as expected (giving, receiving)


### Giving Kudos to a Single User

* Give a single user a kudo using "@user++" or "@user ++"
* Give a single user multiple kudos using "@user ++2"
* Give a single user multiple kudos using "@user +=2"
* Give a single user a kudo using inline emoji "@user :kudo:"
* Give a single user a kudo with any of the above methods and add a note
* Give a single user a kudo with any of the above methods and add a note that includes an emoji


### Giving Kudos to Multiple Users

* Give a kudo to multiple users in same message (`@alice++ @bob++`)
* Give a kudo to a user group by name (`@usergroup++`)
* Give a kudo to a public channel by name (`#public-channel`)
* Give a kudo to local channel using `@channel` (Careful! This will ping everyone)
* Give a kudo to a mixture of channel(s), group(s), and individuals(s) in same message
* Give a kudo in a Slack message thread
* Give a kudo to everyone with `@everyone++` (Careful! This will ping everyone)


### Issuing Commands

* Use `@KudoChest help` to see help
* Use `/kudos help` to see help
* Send Direct Message to @KudoChest: `help`
* Try `/kudos me` or `/kudos stats`
* Try `/kudos stats @user`
* Try `/kudos top`
* Try `/kudos top @user`
* Try `/kudos mute`
* Try `/kudos unmute`


### Private Channels

* Invite the bot to a Direct Message with 1 user
* Invite the bot to a DM with >1 user
* Try `@channel++`
* Try `@user++` to someone in the chat
* Try `@user++` to someone not in the chat


### Dialog (Slack only)

* Enter `/kudos` to open the dialog
* Test usernames/groups/channels, make sure autocomplete works
* Test combinations of keywords in a single submission (see Giving Kudos to Multiple Users above)


### Graphical Responses

* Turn on Day or Night GIF responses, verify they are correct


### Topics

* Try `@user :topic1:`
* Try `@user :topic2: :topic1:`
* Try reacting with `:topic1:`
* Try reacting with multiple topic emoji


## Loot Shop

* Try `/kudos shop`
* Try `/kudos claim`

## Wallboard

* Does it display responses as they occur on the left side? Is the content correct?
* Does it cycle through active profiles on the right side?


## Periodic Jobs

* Ensure token throttling job runs at expected times
* Ensure weekly report emails are correct