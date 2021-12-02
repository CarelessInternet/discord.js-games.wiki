# Methods/Functions

Here lies all of the games you can play with this module.

## rps()

Plays a game of rock paper scissors

### Response

`Promise<'win' | 'tie' | 'loss'>`

### Parameters

```
{
  opponent?: discord.js#GuildMember;
  embed?: {
    // winMessage?: string; /* example: '{user} has won against {opponent}!' */
    tieMessage?: string;
    timeEndMessage?: string;
  }
} & GameParameters
```

### Examples

```js
const { rps } = require('discord.js-games');

client.on('interactionCreate', async interaction => {
  if (!interaction.isCommand()) return;

  if (interaction.commandName === 'rps') {
    const result = await rps({
      message: interaction,
      embed: {
        title: 'RPS with slash command',
        color: 'GREEN',
        winMessage: '{user} congratulations, you won!'
      }
    });
    console.log('result:', result);
  }
});
client.on('messageCreate', message => {
  if (message.content === 'rps') {
    const selectedUser = message.mentions.members?.first();
    rps({
      message,
      opponent: selectedUser
    });
  }
});
```

## slotMachine()

Plays the slot machine

### Response

`Promise<boolean>`

### Parameters

```
{
  emojis: Array<discord.js#EmojiResolvable>;
  embed?: {
    loseMessage?: string;
  }
} & GameParameters
```

### Examples

```js
const { slotMachine } = require('discord.js-games');

client.on('interactionCreate', interaction => {
  if (!interaction.isCommand()) return;

  if (interaction.commandName === 'slot-machine') {
    slotMachine({ message: interaction });
  }
});
client.on('messageCreate', async message => {
  if (message.content === 'slot-machine') {
    const result = await slotMachine({
      message,
      embed: {
        loseMessage: 'lmao you lost'
      }
    });
    console.log('result:' result);
  }
});
```

## connectFour()

Plays a game of connect four

### Response

`Promise<'win' | 'tie' | 'loss'>`

### Parameters

```
{
  opponent?: discord.js#GuildMember;
  embed?: {
    // winMessage?: string; /* example: '{user} has won against {opponent}!' */
    tieMessage?: string;
    timeEndMessage?: string;
  }
} & GameParameters
```

### Examples

```js
const { connectFour } = require('discord.js-games');

client.on('interactionCreate', interaction => {
  if (!interaction.isCommand()) return;

  if (interaction.commandName === 'connect-four') {
    connectFour({ message: interaction });
  }
});
client.on('messageCreate', async message => {
  if (message.content === 'connect-four') {
    const result = await connectFour({
      message,
      embed: {
        timeEndMessage: 'nobody wanted to play connect four anymore',
        tieMessage: 'nobody wins'
      }
    });
    console.log('result:' result);
  }
});
```

## blackjack()

Plays a classic game of blackjack

### Response

`Promise<'win' | 'tie' | 'loss'>`

### Parameters

```
{
  embed?: {
    // winMessage?: string; /* example: '{user} has won against {opponent}!' */
    tieMessage?: string;
    loseMessage?: string;
    timeEndMessage?: string;
  }
} & GameParameters
```

### Examples

```js
const { blackjack } = require('discord.js-games');

client.on('interactionCreate', async interaction => {
  if (!interaction.isCommand()) return;

  if (interaction.commandName === 'blackjack') {
    const result = await blackjack({
      message: interaction,
      embed: {
        color: 'GREEN',
        winMessage: '{user} congratulations, you won!',
        footer: 'wow nice footer'
      }
    });
    console.log('result:', result);
  }
});
client.on('messageCreate', message => {
  if (message.content === 'blackjack') {
    blackjack({ message });
  }
});
```

## dice()

Rolls some dice

### Response

`Promise<boolean>`

### Parameters

```
{
  diceEmojis: EmojiResolvable[];
  dice: number[];
  embed?: {
    loseMessage?: string;
  }
} & GameParameters
```

### Examples

```js
const { dice } = require('discord.js-games');

client.on('interactionCreate', async interaction => {
  if (!interaction.isCommand()) return;

  if (interaction.commandName === 'dice') {
    const result = await dice({
      message: interaction,
      diceEmojis: ['1️⃣', '2️⃣', '3️⃣', '4️⃣', '5️⃣', '6️⃣'],
      dice: [interaction.options.getInteger('side'), interaction.options.getInteger('side2')],
      embed: {
        color: 'GREEN',
      }
    });
    console.log('result:', result);
  }
});
client.on('messageCreate', message => {
  if (message.content === 'dice') {
    dice({
      message,
      diceEmojis: ['1️⃣', '2️⃣', '3️⃣', '4️⃣', '5️⃣', '6️⃣'],
      dice: [5, 2]
    });
  }
});
```