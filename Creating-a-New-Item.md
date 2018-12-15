# How to Create an Item
This wiki page explains the process to create a new item to add in the main game. The example item we will be creating is the **Bug Spray** item. When using this item in battle, it clears the room. If the item is used outside of battle, enemies do not spawn for the next 3 rooms you enter.

## 1. Create Item Class
In the `src/entity/items` directory, create a new JavaScript file for your item. This example will be called `BugSpray`.

```es6
/* src/entity/items/BugSpray.js */
import Item from './Item';
import { ItemType } from './';

export default class BugSpray extends Item {
  constructor( x, y, scene ) {
    super( { x: x, y: y, scene: scene, key: 'bug_spray' } ); // 'bug_spray' is the reference to the sprite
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

## 2. Add Item to `index.js`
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