# How to Create a Mini Game

This wiki page explains the process to create a new mini game to add it to the main game. The example mini game that will be created will be a simple mini game that requires the user to hit the `up` key once the game starts.

## 1. Create Mini Game Class

In the `src/minigames` directory, create a new JavaScript file for your mini game. This example will be called `Reaction`.

```es6
// src/minigames/Reaction.js
import { MiniGame } from './MiniGame';

export default class Reaction extends MiniGame {
  constructor() {
    super( 'Reaction' ); // pass in the scene key (how to reference the scene)
    this.name = 'Reaction';
    this.description = 'A sample mini game';
    this.text = 'React!';
    this.duration = 1000; // time limit in ms, -1 is no limit
  }

  /**
   * Called when the mini game scene is launched
   */
  create( data ) {
    super.create( data );
  }

  /**
   * Called right before the mini game clock starts counting down.
   * Helpful for resetting variables
   */
  startGame() {
    super.startGame();
  }

  /**
   * The main update loop for the mini game
   */
  updateMiniGame( time, delta ) {

  }

  /**
   * Called when the mini game is completed (won / lost)
   */
  reset() {
    super.reset();
  }
}
```

## 2. Add Mini Game to `index.js`

In the `src/minigames/index.js` file, import your new class and then add it to the export object at the bottom. This provides easy access to all mini games.

```es6
// ... (other modules)
import Reaction from './Reaction';

export {
  // ... (other modules)
  Reaction
};
```

## 3. Add Mini Game to `GameScene.js`

In the `src/scenes/GameScene.js` file, import your new class, and then add the scene to the `GameScene` in the `preload()` function.

```es6
import {
  // ... (other modules)
  Reaction
} from '../minigames';

// ...
export default class GameScene extends Phaser.Scene {
  // ...
  preload() {
    // ... (other mini games)
    this.scene.add( 'Reaction', Reaction );
  }
  // ...
}
```

## 4. Launch the Mini Game

To start the mini game from the game scene, call the `playMinigame()` function.

```es6
this.playMinigame( 'Reaction', Difficulty.ADVANCED );
```

This will pause the game and launch the mini game. The game will be paused until the mini game is completed.