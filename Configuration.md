En este artículo se describen cada una de las claves de los ficheros de configuración del bot, tanto el comportamiento que modifican cómo los valores que pueden adoptar.

> Se emplea un sistema clave-valor.

## automod.json
This file controls the settings for the behavior of the bot's autonomous moderation system.
| **Key**                     | **Default value** | **Possible values**                                                                                    | **Meaning**                                                                                                                     |
|-----------------------------|-------------------|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| newMemberTimeDelimiter      | `1800000`           | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) (ms) | The timestamp (in milliseconds) after which a member is no longer considered "new" to the guild.                                |
| newSpammerMemberBanDuration | `1209600000`        | [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) (ms) | Indicates the duration (in milliseconds) that the bans of people who have just joined the guild and who have spammed will last. |

## automodFilters.json
This file controls the operation of each of the autonomous moderation filters to which messages sent by guild members are subjected.

## automodRules.json


## bannedWords.json


## colors.json


## commands.json


### Claves comunes
Claves comunes a todos los comandos

### Claves específicas
Claves específicas de cada comando

## guild.json


## keys.json


## levelingRewards.json


## music.json


## presence.json


## xp.json
