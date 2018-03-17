1. Create a new file to store the information of the command 

![](https://i.imgur.com/6NoVWZi.png)

2. Open the new file and add the basic implementation for a command
```
const commando = require('discord.js-commando');
const fs = require('fs');
const globals = JSON.parse(fs.readFileSync('./storage/globals.json', 'utf8'));

class ExampleCommand extends commando.Command {
  constructor(client) {
    super(client, {
      name: 'example',
      group: 'util',
      memberName: 'example',
      description: 'An example Command!'
    });
  }

  async run(message, args) {
    message.channel.send({embed: {
      color: parseInt(globals.messageColor),
      title: "This is an example command!"
    }});
  }
}

module.exports = ExampleCommand;
```
3. If you create a new command group and a new folder inside the commands folder was made eg. Pokemon register it in bot.js

![](https://i.imgur.com/fwF4yA2.png)

4. run the bot and test the command

![](https://i.imgur.com/SuD6Vma.png)
