This article describes each of the options in the bot's configuration files (found in the [configs/](https://github.com/EasyXploit/HelpBot/tree/master/configs) directory), both the behavior they modify and the values they can take.<br /><br />
For certain configurations, you will need to know the `IDs` of some members/roles/channels, which you can obtain by following [these instructions](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-).

## [automod.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/automod.json)
This file controls the settings for the behavior of the bot's autonomous moderation system.
| **Key**                     | **Default value** | **Data type**                                                                                    | **Description**                                                                                                                     |
|-----------------------------|-------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| newMemberTimeDelimiter      | `1800000`           | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | The timestamp (in `milliseconds`) after which a member is no longer considered "new" to the guild.                                |
| newSpammerMemberBanDuration | `1209600000`        | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | Indicates the duration (in `milliseconds`) that the bans of people who have just joined the guild (defined on the `newMemberTimeDelimiter` key) and who have sent guild invites will last. |

## [automodFilters.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/automodFilters.json)
This file controls the operation of each of the autonomous moderation filters to which messages sent by guild members are subjected.

### Filters:
| **Filter**   | **Description**                                                                                                                                                                                          |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| swearWords   | It is responsible for filtering the messages that contain at least one of the words included in the [bannedWords.json](https://github.com/EasyXploit/HelpBot/wiki/Configuration#bannedwordsjson) file. |
| invites      | Filters messages that contain invite links to other Discord servers.                                                                                                                                     |
| uppercase    | Filters those messages whose use of capital letters exceeds the percentage and the minimum values configured.                                                                                            |
| links        | It's task is to filter the links that members send to text channels.                                                                                                                                     |
| massEmojis   | It is responsible for filtering messages that exceed a certain number of emojis (unicode or server).                                                                                                     |
| massMentions | Filters messages that exceed a certain number of role mentions.                                                                                                                                          |
| massSpoilers | Filters messages that exceed a certain number of spoilers.                                                                                                                                               |
| repeatedText | It's task is to filter those messages that have repetitive text.                                                                                                                                         |

### Common configurations:
| **Key**        | **Default value** | **Data type**                                                                                                                                                                                 | **Description**                                                                                                                                         |
|----------------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| status         | `false`           | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)                                                                                                 | Enables (`true`) or disables (`false`) the application of this filter.                                                                                  |
| action         | `3`               | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)                                                                                                   | Chooses how the content of messages will be moderated:<br /> - `1`: Deletes the message.<br /> - `2`: Warns the member.<br /> - `3`: Deletes and warns. |
| reason         | `N/A`   | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)                                                                                                 | Configures the reason the member is warned and/or noted in the infractions database.                                                                    |
| bypassRoles    | `[]`              | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | List of role IDs ([snowflakes](https://discord.com/developers/docs/reference#snowflakes)) to which the filter is not applied.                                                                                                       |
| bypassChannels | `[]`              | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | List of channel IDs ([snowflakes](https://discord.com/developers/docs/reference#snowflakes)) in which the filter is not applied.                                                                                                    |

### Specific configurations:
| **Key**       | **Filter/s**                           | **Default value/s** | **Data type/s**                                                                               | **Description**                                                           |
|---------------|----------------------------------------|-------------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| minimumLength | uppercase                              | `50`              | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | The minimum size (in `characters`) that a message must have to be filtered. |
| percentage | uppercase                              | `75`              | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | The percentage of capital letters (with respect to the rest of the text) that the message must have to activate the filter. |
| quantity      | massEmojis, massMentions, massSpoilers | `20`, `5`, `10`   | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | The limit of emojis, mentions and spoilers that a message can have.       |

## [automodRules.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/automodRules.json)
In this file, the different sanctions that are applied to members who are sanctioned a certain number of times in a certain period of time, are placed in descending order of verification.
| **Key**  | **Data type**                                                                                     | **Possible value**                            | **Description**                                                                                   |
|----------|---------------------------------------------------------------------------------------------------|-----------------------------------------------|---------------------------------------------------------------------------------------------------|
| action   | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | `tempmute`, `mute`, `kick`, `tempban`, `ban`  | The action (sanction) to be applied on the member.                                                |
| duration | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | Milliseconds                                  | Sets the duration of the action (if applicable).                                                  |
| quantity | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | Number > 0                                    | Indicates the number of violations required to apply the action.                                  |
| age      | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | Milliseconds                                  | The minimum age (time of life) of the sanctions so that they are added to the total of sanctions. |

## [bannedWords.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/bannedWords.json)
This file allows you to add a list with the words that the bot must **filter** in case they are found in the messages that the members send to the server's text channels, and they must be added as a list of keys (without value) as you can see in the default values for the [bannedWords.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/bannedWords.json) file.

## [colors.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/colors.json)
In this file the colors of the [embed](https://discord.com/developers/docs/resources/channel#embed-object) messages that the bot shows to the user are configured.
> Can be a [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), an [hex](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#hexadecimal_notation) [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), or an [RGB](https://developer.mozilla.org/es/docs/Glossary/RGB) [array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).

* `primary`: It is the general color of the bot, used in most cases.
* `error`: Used to display the __highest__ severity errors.
* `error2`: Used to display errors of __minor__ severity.
* `correct`: Used to display correct operations of __most__ importance.
* `correct2`: Used to display correct operations of __minor__ importance.
* `warning`: Used to display important warnings.
* `debugging`: Is the one used for debugging messages.
* `information`: It is used for informative messages.
* `logging`: Is the one used for logging messages.

## [commands.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/commands.json)
This is a list of options that define the behavior of the commands and their additional aliases, as well as who and from where they can be executed.

### Common keys:
Keys common to all commands.
| **Key**                 | **Data type**                                                                                                                                                                                       | **Default value/s**    | **Description**                                                                                                                                                                                                                                                                                   |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| enabled                 | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)                                                                                                 | `true` or `false`      | Defines whether the command is enabled (`true`) or disabled (`false`).                                                                                                                                                                                                                            |
| deleteInvocationCommand | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)                                                                                                 | `true` or `false`      | Indicates whether the invoke command has to be deleted.                                                                                                                                                                                                                                           |
| whitelistedChannels     | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | `[]`                   | A list of the IDs ([snowflakes](https://discord.com/developers/docs/reference#snowflakes)) of the channels where it is allowed to use this command.                                                                                                                                               |
| blacklistedChannels     | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | `[]`                   | A list of the IDs ([snowflakes](https://discord.com/developers/docs/reference#snowflakes)) of the channels where you are __NOT__ allowed to use this command.                                                                                                                                     |
| whitelistedRoles        | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | `["everyone"]` or `[]` | A listing of the IDs ([snowflakes](https://discord.com/developers/docs/reference#snowflakes)) of the roles that are allowed to use this command.<br />If by default a command does not contain the `"everyone"` role, that means that it is a command that you should not allow to any user.      |
| blacklistedRoles        | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | `[]`                   | A list of the IDs ([snowflakes](https://discord.com/developers/docs/reference#snowflakes)) of the roles that are __NOT__ allowed to use this command. |
| additionalAliases       | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | `[]`                   | A list of aliases (in addition to the built-in ones) through which the command can be invoked.                                                                                                                                                                                                    |

### Specific keys:
Specific keys of some commands.
| **Command** | **Key**                            | **Data type**                                                                                                                                                                                       | **Default value/s** | **Description** |
|-------------|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|-----------------|
| dm          | whitelistedRolesToAnonynmousMode   | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | `[]`                |                 |
| rmwarn      | whitelistedRolesToRemoveAnyWarn    | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | `[]`                |                 |
| slowmode    | whitelistedRolesToUseUnlimitedTime | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | `[]`                |                 |
| tempmute    | whitelistedRolesToUseUnlimitedTime | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) <[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | `[]`                |                 |
> This section is under development.


## [customEmojis.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/customEmojis.json)
Este fichero está diseñado para ser _cumplimentado automáticamente_ por el bot.<br />
Aquí se almacenan los emojis que el bot carga en la guild y que son necesarios para el diseño de algunos [embeds](https://discord.com/developers/docs/resources/channel#embed-object).<br /><br />
Si deseas reemplazar los emojis incorporados por otros emojis, puedes hacerlo de dos formas:
* Colocando el ID ([snowflake](https://discord.com/developers/docs/reference#snowflakes)) del emoji de guild que desees, en el campo correspondiente.
* Sustituyendo el fichero del emoji en [resources/emojis/](https://github.com/EasyXploit/HelpBot/tree/master/resources/emojis) (pero conservando el mismo nombre).

## [guild.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/guild.json)
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum nec felis odio. Sed ut mi quis orci bibendum lacinia id vel lorem. Suspendisse porta ante egestas porttitor vestibulum. Sed commodo magna id mi hendrerit, ac convallis purus bibendum. Curabitur ornare tincidunt rutrum. Nam id lacinia turpis.

## [keys.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/keys.json)
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum nec felis odio. Sed ut mi quis orci bibendum lacinia id vel lorem. Suspendisse porta ante egestas porttitor vestibulum. Sed commodo magna id mi hendrerit, ac convallis purus bibendum. Curabitur ornare tincidunt rutrum. Nam id lacinia turpis.

## [levelingRewards.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/levelingRewards.json)
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum nec felis odio. Sed ut mi quis orci bibendum lacinia id vel lorem. Suspendisse porta ante egestas porttitor vestibulum. Sed commodo magna id mi hendrerit, ac convallis purus bibendum. Curabitur ornare tincidunt rutrum. Nam id lacinia turpis.

## [music.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/music.json)
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum nec felis odio. Sed ut mi quis orci bibendum lacinia id vel lorem. Suspendisse porta ante egestas porttitor vestibulum. Sed commodo magna id mi hendrerit, ac convallis purus bibendum. Curabitur ornare tincidunt rutrum. Nam id lacinia turpis.

## [presence.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/presence.json)
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum nec felis odio. Sed ut mi quis orci bibendum lacinia id vel lorem. Suspendisse porta ante egestas porttitor vestibulum. Sed commodo magna id mi hendrerit, ac convallis purus bibendum. Curabitur ornare tincidunt rutrum. Nam id lacinia turpis.

## [xp.json](https://github.com/EasyXploit/HelpBot/blob/master/configs/xp.json)
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum nec felis odio. Sed ut mi quis orci bibendum lacinia id vel lorem. Suspendisse porta ante egestas porttitor vestibulum. Sed commodo magna id mi hendrerit, ac convallis purus bibendum. Curabitur ornare tincidunt rutrum. Nam id lacinia turpis.