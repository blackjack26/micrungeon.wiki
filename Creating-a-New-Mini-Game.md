# How to Create a Mini Game

This wiki page explains the process to create a new mini game to add it to the main game. The example mini game that will be created will be a simple mini game that requires the user to hit the `up` key once the game starts.

## 1. Create Mini Game Class

In the `src/minigames` directory, create a new JavaScript file for your mini game. This example will be called `Reaction`.

```es6
/* src/minigames/Reaction.js */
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
/* src/minigames/index.js */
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
/* src/scenes/GameScene.js */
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
/* src/scenes/GameScene.js */
this.playMinigame( 'Reaction', Difficulty.ADVANCED );
```

This will pause the game and launch the mini game. The game will be paused until the mini game is completed.

## 5. Add Keyboard Bindings to Mini Game

If the mini game requires keyboard bindings, they can easily be mapped to an object by calling the `KeyBinding.createKeys()` function in the `create()` method of the mini game. Currently only `left` `right` `up` `down` and `interact` are mapped.

```es6
/* src/minigames/Reaction.js */
import KeyBinding from '../util/KeyBinding';

export default class Reaction extends MiniGame {

  create() {
    this.keys = KeyBinding.createKeys( this, [ 'up', 'left' ] );
  }

}
```

With the output stored in `this.keys`, the keys can be accessed in the update methods to game user input. For example, we want to get when the user hits the `up` key once the mini game has started.

```es6
/* src/minigames/Reaction.js */
export default class Reaction extends MiniGame {

  updateMiniGame( time, delta ) {
    if ( this.keys.up.isDown ) {
      // do something
    }
  }

}
```

## 6. Adding Win / Lose Logic

To add win or lose logic to your mini game, within your mini game class call the `win()` and `lose()` functions when appropriate. By default, if the time limit is reached, the `lose()` function will automatically be called. In our example game, we want to add the `win()` function when the player hits the `up` key.

```es6
/* src/minigames/Reaction.js */
if ( this.keys.up.isDown ) {
  this.win();
}
```

If we wanted the player to lose if the `left` key was pressed, we could add the following:

```es6
/* src/minigames/Reaction.js */
if ( this.keys.left.isDown ) {
  this.lose();
}
```