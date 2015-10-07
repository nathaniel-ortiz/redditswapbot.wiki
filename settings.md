# Settings

### [reddit]
* user_agent: The bot's username
* username: The bot's username
* password: The bot's password
* subreddit: The subreddit the bot will be running on
* multiprocess: Leave as false, the bot does not currently support multiprocess functionality

### [trade]
* link_id: The post ID for the current confirmed trade thread
* equal: What the bot will respond with if a user attempts to confirm a trade with themselves
* age: What the bot will respond with if a user's account age is lower than the threshold(14 days)
* karma: What the bot will respond with if a user's account karma is lower than the threshold(10 link and comment karma)
* added: What the bot will respond when a user's trade is added
* sleep: The time the bot will sleep for after all trades have been confirmed

### [price]
* link_id: The post ID for the current price check thread

### [heatware]
* link_id: The post ID for the current Heatware thread
* regex: The regular expression for the Heatware URL searching
* respond: Whether or not to respond when a Heatware URL is added

### [post]
* start: ???
* end: ???
* name: ???
* text: What the bot puts in the body of Confirmed Trade Thread post
* msg_title: What the title of the modmail is when the new trade thread is posted
* message: The body of the message when the bot sends a modmail