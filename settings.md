# Settings

### [reddit]
* user_agent: The bot's username
* username: The bot's username
* password: The bot's password
* subreddit: The subreddit the bot will be running on
* multiprocess: Leave as false, the bot does not currently support multiprocess functionality

### [logging]
* dest: The destination to save the logs(flatfile or mysql)

### [mysql]
* hostname: MySQL server IP address(if using MySQL)
* username: MySQL server username(if using MySQL)
* password: MySQL server password(if using MySQL)
* database: MySQL database name(if using MySQL)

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