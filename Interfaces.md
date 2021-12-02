# Interfaces

All interfaces if for some reason required when creating a TypeScript discord bot with this module.

## GameParameters

```ts
import { ColorResolvable, CommandInteraction, Message } from 'discord.js';

export interface GameParameters {
  message: Message | CommandInteraction;
  embed?: {
    title?: string;
    color?: ColorResolvable;
    footer?: string;
    winMessage?: string;
  };
}
```

## Buttons

```ts
import { MessageButtonStyleResolvable } from 'discord.js';

export interface Buttons {
  id: string;
  label: string;
  style: MessageButtonStyleResolvable;
}
```

## BlackjackCard

```ts
export interface BlackjackCard {
  code: string;
  value: string;
  suit: 'SPADES' | 'DIAMONDS' | 'HEARTS' | 'CLUBS';
}
```

## RPSReacted

```ts
import { Snowflake } from 'discord.js';

export interface RPSReacted {
  userId: Snowflake;
  customId: string;
}
```