# Changelog

### THIS IS changelog file has not been updated for ages the last bot update as of 29/3/2026 was on 27/3/2026

## THIS IS changelog file has not been updated for ages the last bot update as of 29/3/2026 was on 27/3/2026

# THIS IS changelog file has not been updated for ages the last bot update as of 29/3/2026 was on 27/3/2026


## 07/06/24
**listing bot update**
version: `2.0.5`
- `/vouch` command now exists. Make sure you have `customerRoleId` and `vouchChannelId` set in config.
- `/config guide`
- `/config test`
- `/config explain`
- `/restart` now has a 60 second cooldown to prevent the bot from not turning back on if restarted twice in 60 seconds.
- `/panel` now allows custom titles and descriptions (not tested).

## 15/06/24
**listing bot update**
version: `2.0.6`
- Added vouch restore.
- New values now same as blockhelper again.
- Some util rewrite and cleanup.
- New config value for individual ticket type pings for buy/sell for accounts/profiles/coins.
- Auto-remove listings from database if server exists but channel does not.
- Auto-remove tickets from database if server exists but channel does not.
- Nice status messages on closing ticket now.
- Added anonymous and non-anonymous option to list profile.
  `/restart` to update. If there are any issues, please let me know!

## 17/06/24
**listing bot update**
version: `2.0.7`
*Bug fixes mainly*
- When someone vouches, instead of it saying "Amount Purchased:" it now says "Purchased:".
- Fixed some bugs with ticket close.
- Fixed config guide, view, and test not working since it was over Discord character limit.
  `/restart` to update. If there are any issues, please let me know!

## 23/06/24
**listing bot update**
version: `2.0.8`
*Temp fix, bigger update coming today or tomorrow*
- `/close` and close button fixed.
  `/restart` to update. If there are any issues, please let me know!

## 24/06/24
**listing bot update**
version: `2.0.9`
*MFA tickets + ping roles for exchange, middleman, buy MFA, sell MFA, ironman category, and seller logs channel. Full changelogs below*
- Config updates (`exchangeTicketPingRoleId`, `middlemanTicketPingRoleId`, `buyMFATicketPingRoleId`, `sellMFATicketPingRoleId`, `ironmanCategoryId`, and `sellerLogsChannelId`). Use `/config explain-<key>` if you want more info about them.
- `/panel` now lets you use `\n` to make a new line in the description.
- Ironman-specific channel name + category for listing Skyblock accounts.
- Buy and sell MFA's `/panel MFA` to make an MFA panel.
- Bot now checks members every 6 hours to see if they have a seller role but are not in the seller database; it updates the database accordingly.
- Added a `sellerLogsChannelId` to config. Please set it in config for future updates.
- Update to config: since there are now more than 25 items, the commands have been split into subcommands (`update-role`, `update-channel`, `update-category`, `update-price`) and (`explain-role`, `explain-channel`, `explain-category`, `explain-price`) and (`test-role`, `test-channel`, `test-category`, `test-price`). Use `config guide` or `view` for an overall test on your config.
  `/restart` to update. If there are any issues, please let me know!

## 29/06/24
**listing bot update**
version: `2.0.11`
*Seller log use + nom value option*
- Account config lets you change the default values you want to use (either blockhelper or nom values).
- Lowball and value will auto-use blockhelper if not set to use nom with account config.
- Seller logs now have an actual use. Please set a `sellerLogsChannelId` in config, or you will get messaged the logs.
  `/restart` to update. If there are any issues, please let me know!

## 12/07/24
**listing bot update**
version: `2.0.12`
*Category IDs for all ticket types, bug fixes, embed commands*
- Fixed vouch being able to be spammed and also fixed it not giving customer role on user vouching (non-anonymously).
- You can now close tickets even if the user is not in the guild anymore.
- Accounts now get auto-sorted in category from lowest price to highest when a new account is listed (may have minor bugs due to Discord API).
- Profiles now get auto-sorted in category from lowest price to highest when a new profile is listed (may have minor bugs due to Discord API).
- Request account panel (lets users put in their budget, desired stats, and payment methods, and makes a ticket).
- `/embed source`
- `/embed send`
- `/embed edit`
- The above embed commands let you make custom embeds to your liking. Use `/embed source` to view and edit an embed, then use `/embed send`.
- Set certain categories for most ticket types. If not set, tickets will go into buy or sell category depending on ticket type.
- Fixed `/changeprice`.
  `/restart` to update. If there are any issues, please let me know!

## 12/07/24
**listing bot update**
version: `2.0.13`
*Update command and profile requesting*
- `/update` now updates the stored data for the username/profile (API data from Hypixel, use if data is outdated or inaccurate).
- `/panel type: requestProfile`
  `/restart` to update. If there are any issues, please let me know!

## 14/07/24
**listing bot update**
version: `2.0.14`
*Bug fix + Tags + Offering on listings*
- fixed `/account lowball`
- added price option to delist incase it was not sold for the amount listed for
- added offering option to list skyblock and list profile
- added tags
  `/restart` to update. If there are any issues, please let me know!
