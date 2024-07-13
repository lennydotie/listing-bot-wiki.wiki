# Configuration

Setting up the configuration for the Listing Bot is essential. Below is a guide on how to configure various settings within the bot. Ensure you have the necessary permissions before making changes. After making changes, you may need to restart the bot for them to take effect.

## Configuration Keys

### Role Configuration

- **sellerRoleId**: The role ID for the seller role in the Discord server. The bot must have a higher role than this role.
- **customerRoleId**: The role ID for the customer role in the Discord server. The bot must have a higher role than this role.
- **skyblockPingRoleId**: The role ID for Skyblock account ping role, which will be pinged when a new Skyblock account is listed by default.
- **skyblockProfileRoleId**: The role ID for Skyblock profiles ping role, which will be pinged when a new Skyblock profile is listed by default.
- **memberRoleId**: The role ID for members that are verified so they can see listed profiles/accounts.
- **buyCoinTicketPingRoleId**: The role ID for buy coin ticket ping role, which will be pinged when a new buy coin ticket is created. (Seller role will be pinged by default)
- **sellCoinTicketPingRoleId**: The role ID for sell coin ticket ping role, which will be pinged when a new sell coin ticket is created. (Seller role will be pinged by default)
- **buyAccountTicketPingRoleId**: The role ID for buy account ticket ping role, which will be pinged when a new buy account ticket is created. (Seller role will be pinged by default)
- **sellAccountTicketPingRoleId**: The role ID for sell account ticket ping role, which will be pinged when a new sell account ticket is created. (Seller role will be pinged by default)
- **buyProfileTicketPingRoleId**: The role ID for buy profile ticket ping role, which will be pinged when a new buy profile ticket is created. (Seller role will be pinged by default)
- **sellProfileTicketPingRoleId**: The role ID for sell profile ticket ping role, which will be pinged when a new sell profile ticket is created. (Seller role will be pinged by default)
- **exchangeTicketPingRoleId**: The role ID for exchange ticket ping role, which will be pinged when a new exchange ticket is created. (Seller role will be pinged by default)
- **middlemanTicketPingRoleId**: The role ID for middleman ticket ping role, which will be pinged when a new middleman ticket is created. (Seller role will be pinged by default)
- **buyMFATicketPingRoleId**: The role ID for buy MFA ticket ping role, which will be pinged when a new buy MFA ticket is created. (Seller role will be pinged by default)
- **sellMFATicketPingRoleId**: The role ID for sell MFA ticket ping role, which will be pinged when a new sell MFA ticket is created. (Seller role will be pinged by default)

### Channel Configuration

- **vouchChannelId**: The channel ID for the vouch channel in the Discord server. The bot must have permissions to create webhooks in this channel.
- **sellerLogsChannelId**: The channel ID for the seller logs channel in the Discord server. The bot must have permissions to send messages in this channel.
- **transcriptsChannelId**: The channel ID for the transcripts channel where all tickets will be logged.
- **soldAccountsChannelId**: The channel ID for the sold accounts/profiles channel where all sold accounts/profiles will go.

### Category Configuration

- **accountCategoryId**: The category ID where you want accounts to go. The bot must have permissions to create channels in this category.
- **ironmanCategoryId**: The category ID where you want ironman accounts to go. The bot must have permissions to create channels in this category.
- **profileCategoryId**: The category ID where you want profiles to go. The bot must have permissions to create channels in this category.
- **buyCategoryId**: The category ID where buy tickets will go in your server. The bot must have permissions to create channels in this category.
- **sellCategoryId**: The category ID where sell tickets will go in your server. The bot must have permissions to create channels in this category.
- **buyCoinsCategoryId**: The category ID where buy coin tickets will go in your server. The bot must have permissions to create channels in this category.
- **buyAccountsCategoryId**: The category ID where buy account tickets will go in your server. The bot must have permissions to create channels in this category.
- **buyProfilesCategoryId**: The category ID where buy profile tickets will go in your server. The bot must have permissions to create channels in this category.
- **buyMFACategoryId**: The category ID where buy MFA tickets will go in your server. The bot must have permissions to create channels in this category.
- **sellCoinsCategoryId**: The category ID where sell coin tickets will go in your server. The bot must have permissions to create channels in this category.
- **sellAccountsCategoryId**: The category ID where sell account tickets will go in your server. The bot must have permissions to create channels in this category.
- **sellProfilesCategoryId**: The category ID where sell profile tickets will go in your server. The bot must have permissions to create channels in this category.
- **sellMFACategoryId**: The category ID where sell MFA tickets will go in your server. The bot must have permissions to create channels in this category.
- **exchangeCategoryId**: The category ID where exchange tickets will go in your server. The bot must have permissions to create channels in this category.
- **middlemanCategoryId**: The category ID where middleman tickets will go in your server. The bot must have permissions to create channels in this category.

### Price Configuration

- **buyCoinPrice**: The price for buying coins. (e.g., 0.055 for 55$/b, used for /buy command and coin panel)
- **sellCoinPrice**: The price for selling coins. (e.g., 0.025 for 25$/b, used for /sell command and coin panel)

## Updating Configuration

You can update the configuration using the following commands:

- **/config update-role**: Updates a role configuration value.
- **/config update-channel**: Updates a channel configuration value.
- **/config update-category**: Updates a category configuration value.
- **/config update-price**: Updates a price configuration value.
- **/config update-raw**: Updates the configuration with raw JSON input.

### Example Commands

- **Updating a Role**:
  ```sh
  /config update-role key:sellerRoleId role:@Seller
  ```

- **Updating a Channel**:
  ```sh
  /config update-channel key:vouchChannelId channel:#vouches
  ```

- **Updating a Category**:
  ```sh
  /config update-category key:accountCategoryId category:#Accounts
  ```

- **Updating a Price**:
  ```sh
  /config update-price key:buyCoinPrice value:0.055
  ```

- **Updating Raw JSON**:
  ```sh
  /config update-raw json:'{"sellerRoleId": "123456789012345678", "vouchChannelId": "123456789012345678", ...}'
  ```

## Viewing Configuration

To view the current configuration, use the command:
```sh
/config view
```

## Testing Configuration

To test the bot's permissions for a specific configuration key, use the commands:
- **/config test-role**
- **/config test-channel**
- **/config test-category**
- **/config test-price**

## Configuration Guide

For a detailed explanation of all configuration values, use:
```sh
/config guide
```

This will provide you with a comprehensive guide on how to set up and configure the bot.

If you have any questions or encounter issues, please contact me.