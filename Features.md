# Commands and Features

## Owner Features:

- **User Management:**
  - Block users from using the bot’s commands.
  - Add or remove users with owner-level command access.
  - Add or remove sellers which gives the seller role and permissions in the bot.

- **Configuration Management:**
  - Update roles, channels, categories, and prices in the bot’s config.
  - View the entire bot configuration.
  - Upload raw JSON config files.
  - Explain and test various config values.
  - Detailed config guide for all values.

- **Data Management:**
  - Completely wipe all data stored in the selected database.
  - Restore account listings, profiles, or vouch messages if a guild is deleted.

- **Embed Management:**
  - Get the source embed JSON of a message link.
  - Send and edit embeds using JSON.

- **Panel Management:**
  - Send pre-made embed panels for various actions, such as selling Skyblock accounts or requesting a middleman.

- **Bot Maintenance:**
  - Restart the bot and apply updates.
  - Spam ping users up to 10 times.

## Seller Features:

- **Listing Management:**
  - Create and list Skyblock accounts or profiles with detailed information.
  - Update the price of listings.
  - Mark items as sold and remove them from the database and channels.
  - Allow a offering feature for people to offer a certain amount on listings

- **Information Retrieval:**
  - Find information about listings using various identifiers.
  - Get detailed info about channels or specific listings.

- **Ticket Management:**
  - Manage tickets by adding/removing users, closing, claiming, and unclaiming tickets.

- **Vouch System:**
  - Request vouches from customers with options for anonymous or non-anonymous reviews.

- **Tags System:**
  - /tag add remove and list, !payments if you set a payment tag and ![TagName] it will reply with tag content

## General Features:

- **2FA Code Generation:**
  - Generate 2FA codes using a secret phrase.

- **Account Valuation:**
  - Get lowball and value prices for accounts and profiles.
  - Configure valuation methods.

- **Price Calculations:**
  - Calculate the worth of coins in USD or vice versa for buying and selling.

- **Bot Information:**
  - Retrieve bot metrics such as ping, latency, uptime, memory usage, and CPU count.

- **General Information:**
  - Provide detailed information about the Listing Bot.

## Owner Commands:

- **Block add and remove:** Block a user from using the bot's commands.
- **config update-role:** Update the role of a config value.
- **config update-channel:** Update the channel of a config value.
- **config update-category:** Update the category of a config value.
- **config update-price:** Update the price of a config value.
- **config view:** View your entire config.
- **config update-raw:** Upload a raw JSON file of your new config.
- **config explain-role:** Explain the selected role config value.
- **config explain-channel:** Explain the selected channel config value.
- **config explain-category:** Explain the selected category config value.
- **config explain-price:** Explain the selected price config value.
- **config test-role:** Test the selected role config value set.
- **config test-channel:** Test the selected channel config value set.
- **config test-category:** Test the selected category config value set.
- **config test-price:** Test the selected price config value set.
- **config guide:** Provides an explanation of all the config values.
- **dump:** Completely wipes all the data stored in the selected database.
- **embed source:** Get the source embed JSON of a message link that links to an embed.
- **embed send:** Send an embed using embed JSON in a specific channel.
- **embed edit:** Edit a pre-existing embed sent by the bot using embed JSON.
- **owner add and remove:** Add or remove a user to let them use all these owner commands.
- **panel:** Send a pre-made embed panel for various actions (e.g., selling skyblock accounts, requesting a middleman).
- **pinger:** Spam pings someone up to 10 times.
- **restart:** Restart the bot and update it if an update is available.
- **restore:** Restore account listings and profiles or vouch messages if your guild was deleted.
- **seller add and remove:** Give users seller permissions and auto-assign the set seller role in config.

## Seller Commands:

- **list skyblock:** Takes the username, cost, payment methods, anonymous, ping everyone, and profile, fetches the account info, creates the embed listing, and sends the embed.
- **list profile:** Takes the username, cost, payment methods, anonymous, ping everyone, and profile, fetches the profile info, creates the profile embed listing, and sends the embed.
- **changeprice:** Updates the cost of an account or profile in the channel the command is run in.
- **delist:** Marks an item as sold, deletes it from the database, and removes it from the channel.
- **find:** Finds information about a listing using the channel, account number, username, or UUID.
- **info:** Gets info about the channel the command was run in or the specified channel.
- **ticket add, remove, close, claim, and unclaim:** Manage ticket users, close tickets, claim, and unclaim tickets.
- **update:** Re-fetches and updates data about a listing.
- **vouch:** Requests a vouch from customers, allowing them to review non-anonymously or anonymously.
- **tag add, remove and list:** Lets sellers set custom commands essentially, they can be used by !payments or ![tagname]

## Other Commands:

- **2fa:** Generates a 2FA code using the secret phrase, similar to [Zyger's 2FA](https://zyger.net/middleman/2fa).
- **account lowball, value, and config:** Gets the lowball and value price of an inputted username and profile. Config allows owners to choose a valuation method.
- **buy:** Calculates the worth of coins in USD or vice versa at buy pricing.
- **sell:** Calculates the worth of coins in USD or vice versa at sell pricing.
- **latency:** Returns bot info such as ping, latency, uptime, memory usage, and CPU count.
- **information:** Provides info about the Listing Bot.

These are all the commands available for the Listing Bot. (there is likely more since if this is over a week old its outdated)

- [Configuration](./Configuration)