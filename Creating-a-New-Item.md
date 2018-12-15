# How to Create an Item
This wiki page explains the process to create a new item to add in the main game. The example item we will be creating is the **Bug Spray** item. When using this item in battle, it clears the room. If the item is used outside of battle, enemies do not spawn for the next 3 rooms you enter.

## 1. Create Item Image
Create a 18x18 image (16x16 with 2px of padding) of the item. Create a directory in the `assets/items/` directory using a key that you can remember. For example, we will use `bug_spray` for our example item. Thus, we shall save the image in a directory called `assets/items/bug_spray/bug_spray.png`. 

## 2. Create a Normal Image for the Item 
Create another 18x18 normal image of the item. See [https://en.wikipedia.org/wiki/Normal_mapping](https://en.wikipedia.org/wiki/Normal_mapping) for information about normal mapping. Save the image in the save folder created before with the same filename except with `_n` after the filename. Our file will be stored as `assets/items/bug_spray/bug_spray_n.png`.

## 3. Load Images into the Game
In the `BootScene.js` file, load in the images just created, using the same naming conventions as above (`bug_spray`).
```es6
/* src/scenes/BootScene.js */
export default class BootScene extends Phaser.Scene {
  // ... (other code)
  loadItems() {
    // ... (other items)
    this.loadItem( 'bug_spray' );
  }
}
```

## 4. Create Item Class
In the `src/entity/items` directory, create a new JavaScript file for your item. This example will be called `BugSpray`.

```es6
/* src/entity/items/BugSpray.js */
import Item from './Item';
import { ItemType } from './';

export default class BugSpray extends Item {
  constructor( x, y, scene ) {
    super( { x: x, y: y, scene: scene, key: 'bug_spray' } ); // 'bug_spray' is the key used above for the images
    this.itemType = ItemType.ANY; // Can be ANY, BATTLE, MINIGAME, PASSIVE
    this.name = 'Bug Spray';
  }

  /**
   * Called when the player uses the item (clicks on it in the inventory)
   */
  use( config ) {

  }
}
```

The `config` object passed into the `use()` function has the following attributes:
- `config.player` - The player in the game
- `config.scene` - The current scene
- `config.battle` - The current battle taking place

Not all of these have to be used, but they are available for use. More can be added.

## 5. Add Item `use()` Logic
In the `use()` function created above, add the logic that will be executed when the player selects the item from their inventory.

In this case, there are two contexts in which the item can be used, in battle, and while exploring. If used in battle, the `config.battle` object will be non-null, otherwise it will be.

For the in-battle logic, we will slay all enemies in the room and display a message.
```es6
import Message from '../../scenes/elements/Message';

export default class BugSpray extends Item {
  // ... (other code)
  use( config ) {
    if ( config.battle != null ) {
      Message.status( 'The bug spray knocked out the enemies', config.scene );
      config.battle.slayAll();
    }
  }
}
```

Then for the exploring logic, we will prevent enemy spawning for 3 rooms by creating a room cooloff. After 3 rooms have been entered, enemy spawning will be enabled again. Also a message will be displayed to the player.
```es6
use( config ) {
  // ... (other code)
  else if ( config.scene ) {
    Message.status( 'Bug spray has been applied', config.scene );
    config.scene.preventSpawn = true;
    config.sene.roomCooloffs[ 'bug_spray' ] = {
      remaining: 3, // number of rooms until callback() is executed
      callback: () => { // function executed after remaining rooms is 0
        config.scene.preventSpawn = false;
        Message.status( 'The bug spray has worn off', config.scene );
      }
    };
  }
}
```

## 6. Add Item to `index.js`
In the `src/entity/items/index.js` file, import your new class and then add it to the export object at the bottom. This provides easy access to all items.

```es6
/* src/entity/items/index.js */
// ... (other modules)
import BugSpray from './BugSpray';

const items = { /* other modules */, BugSpray };

export {
  // ... (other modules)
  BugSpray
};
```

## 7. Make Item Drop in Battle
If the item will be dropped after defeating an enemy, add it to the `BattleDrop.js` class.

```es6
/* src/battle/BattleDrop.js */
import { /* other modules */, BugSpray } from '../entity/items';

static drop( x, y, scene ) {
  // ... (other code)
  else if ( num >= 50 && num < 65 ) {
    new BugSpray( x, y, scene );
  }
}
```

The `num` is a number between 0 and 100 (exclusive). Picking the range 50-65, is 15% of the random range, thus a 15% of dropping.