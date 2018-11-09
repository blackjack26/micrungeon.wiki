# How to Create a Sprite Animation Atlas

This wiki page explains the process to add a sprite sheet (atlas) to the main game. An atlas is usually used when an animated sprite is desired in the game.

## 1. Create Atlas Image

Using a photo editing tool like Paint.NET or Gimp, create your sprite sheet and save it in the `.png` format.

## 2. Create Atlas JSON

Using a tool like [Texture Packer](https://www.codeandweb.com/texturepacker), create the atlas JSON file that maps the image you just created to specific `filenames`. These filenames are used to create each frame in the sprite animation.

The JSON file will look something like:

```json
{
  "frames": [
    {
      "filename": "sample\/frame1",
      "frame": {
         
      },
    },
    {
      "filename": "sample\/frame2",
      "frame": {

      },
    }
  ]
}
```

## 3. Add Files to Game Project

Once you have the `.png` and `.json` files created, add them to the `assets/` directory. You can put them in a subdirectory beneath the `assets/` directory, just remember the path to your files.

## 4. Load the Atlas

Open the `src/scenes/BootScene.js` file and navigate to the bottom of the `preload()` function. Here you need to load your atlas into the scene (replace the text in \<brackets\>):

```es6
preload() {
  // ...
  this.load.atlas( '<atlas-key>', 'assets/<path-to-png>', 'assets/<path-to-json>' );
}
```

- **altas-key** - How to reference the atlas after is has been loaded
- **path-to-png** - The path to your `.png` file
- **path-to-json** - The path to your `.json` file

## 5. Add Animations to the Scene

Open the `src/util/Animation.js` file and navigate to the `createAnimations()` function. Here you will create all of the animations within your atlas (based on the format of your JSON file).

Use the `addDynamicAnim()` for animations with multiple frames. Use the `addStaticAnim()` for just a single frame.

### Example

Based on the [JSON above](#2-create-atlas-json) a dynamic animation can be created. Let's say we loaded the atlas with a name `sample-sprites`. The code to add in the `createAnimations()` method would look like:

```es6
function createAnimations( scene ) {
  // ...
  addDynamicAnim( scene, 'sample', 'sample/frame', 'sample-sprites', 1, 2, 10, -1, 0 );
}
```

- `'sample'` is the name of the animation you are creating.
- `'sample/frame'` is the prefix of all the filenames for frames we want to use found in the `.json` file
- `'sample-sprites'` is the name of our atlas
- `1` is the first frame (Note: In the JSON file you'll see this as `"sample/frame1"`)
- `2` is the last frame (Note: In the JSON file you'll see this as `"sample/frame2"`)
- `10` is the frame rate
- `-1` is the repeat (-1 for infinity)
- `0` is the repeat delay

### Add Dynamic Animation Method
`addDynamicAnim( scene, animKey, framePrefix, atlasKey, start, end [, frameRate] [, repeat] [, repeatDelay] )`

| Name | Type | Argument | Default | Description |
|:---- |:---- |:-------- |:-------:|:----------- |
| `scene` | Phaser.Scene | | | The scene to add the animation to |
| `animKey` | string | | | The key that the animation will be associated with |
| `framePrefix` | string | | | The prefix of the key that describes the filename in the JSON |
| `atlasKey` | string | | | The key that describes the loaded Atlas |
| `start` | number | | | The number of the first frame |
| `end` | number | | | The number of the last frame |
| `frameRate` | number | \<optional\> | 10 | The frame rate of playback in frames per second |
| `repeat` | number | \<optional\> | -1 | Number of times to repeat the animation (-1 for infinity) |
| `repeatDelay` | number | \<optional\> | 0 | Delay before the animation repeats. Value given in milliseconds. |


### Add Static Animation Method
`addStaticAnim( scene, animKey, frameKey, atlasKey )`

| Name | Type | Argument | Default | Description |
|:---- |:---- |:-------- |:-------:|:----------- |
| `scene` | Phaser.Scene | | | The scene to add the animation to |
| `animKey` | string | | | The key that the animation will be associated with |
| `frameKey` | string | | | The key that describes the filename in the JSON |
| `atlasKey` | string | | | The key that describes the loaded Atlas |

## 6. Add Atlas to Entity

When you create your entity and add it to the scene, reference the `<atlas-key>` you named in [step 4](#4-load-the-atlas).

```es6
// src/scenesGameScene.js
create() {
  // ...
  const ent = new SampleEntity( {
    scene: this,
    key: '<atlas-key>',
    x: 0,
    y: 0
  } );
}
```

## 7. Play the Animation

In your entity's class, call the `play()` method with the name of your animation you created in [step 5](#5-add-animations-to-the-scene).

```es6
// src/entity/MyEntity.js
this.anims.play( 'sample' );
```