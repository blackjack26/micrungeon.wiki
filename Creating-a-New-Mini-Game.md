# How to Create a Mini Game

This wiki page explains the process to create a new mini game to add it to the main game. The example mini game that will be created will be a simple mini game that requires the user to hit the `up` key once the game starts.

## 1. Create Mini Game Class

In the `src/minigames` directory, create a new JavaScript file for your mini game. This example will be called `Reaction`.

```es6
// src/minigames/Reaction.js
import { MiniGame } from './MiniGame';

export default class Reaction extends MiniGame {
  constructor() {
    super( 'Reaction' );
    this.name = 'Reaction';
    this.description = 'A sample mini game';
    this.text = 'React!';
    this.duration = 1000; // time limit in ms, -1 is no limit
  }
}
```