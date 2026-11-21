This section describes the bot's ability to run preprogrammed scripts, which are located in the [handlers/commands/chatCommands/run/run.js](https://github.com/EasyXploit/HelpBot/blob/master/handlers/commands/chatCommands/run/run.js) file.<br />
Below are the scripts that are integrated by default in the bot, but it is also possible to [add new scripts](https://github.com/EasyXploit/HelpBot/wiki/Preprogrammed-scripts#add-new-scripts).

## Integrated scripts
> The command to run these (and [custom](https://github.com/EasyXploit/HelpBot/wiki/Preprogrammed-scripts#add-new-scripts) scripts as well) is `/run <script name> [parameter/s]` (as described in the [Commands](https://github.com/EasyXploit/HelpBot/wiki/Commands#tools) section).

| **Script name** | **Parameter/s**   | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-----------------|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| welcome         | `<@member \| id>`   | Forces the execution of the `guildMemberAdd` event for the specified member.                                                                                                                                                                                                                                                                                                                                                                                                                |
| goodbye         | `<@member \| id>`   | Forces the execution of the `guildMemberRemove` event for the specified member.                                                                                                                                                                                                                                                                                                                                                                                                             |

## Add new scripts
Despite the fact that this bot is open-source and therefore you can make all the modifications you want to the code, I have designed this file specifically to execute small pieces of code and not alter the operation of the rest of the program in the process.<br /><br />
To add a new script, you'll need to add a new `case` to the `switch` statement that handles the execution of the scripts based on the `interaction.options._hoistedOptions[0].value` parameter, as follows:
```js
switch (interaction.options._hoistedOptions[0].value) {
      case 'welcome':
              //Some code ...
              break;
      case 'goodbye':
              //Some code ...
              break;
      case 'yourNewScriptName':
              //Your new code will be here!
              break;
      default:
              //Some code ...
              break;
}
```

***

If you need to access parameters that the user provides, you will need to access the `interaction.options._hoistedOptions[1]` [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object).<br />
E.g. `const parameters = interaction.options._hoistedOptions[1].value;`