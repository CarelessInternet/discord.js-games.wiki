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