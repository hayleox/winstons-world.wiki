This page will show you how to use Tiled, the software we use to edit our maps and tilesets.

**N.B.** If you have not already set up Tiled for the first time, please see [Getting started § Setting up Tiled](./Getting-started#setting-up-tiled).

**Table of Contents**

* [Tiled user manual](#tiled-user-manual)
* [Editing maps](#editing-maps)
  * [Layers](#layers)
    * [Platforms](#platforms)
    * [Mobs](#mobs)
    * [Messages](#messages)
  * [Saving and exporting](#saving-and-exporting)
  * [Creating new maps](#creating-new-maps)
* [Editing tilesets](#editing-tilesets)
  * [Editing existing tiles](#editing-existing-tiles)
  * [Adding new tiles](#adding-new-tiles)

## Tiled user manual
This wiki page covers a lot of the specifics of using Tiled as it relates to this game. For more general information about how to use Tiled, you should refer to [Tiled's user manual](https://doc.mapeditor.org/en/stable/). However, be aware that Tiled is a very complex tool, and our game only uses a small portion of its features. Virtually all of the features we're using are covered in the first seven chapters of the Tiled manual:

* [Introduction](https://doc.mapeditor.org/en/stable/manual/introduction/)
* [Working with Layers](https://doc.mapeditor.org/en/stable/manual/layers/)
* [Editing Tile Layers](https://doc.mapeditor.org/en/stable/manual/editing-tile-layers/)
* [Working with Objects](https://doc.mapeditor.org/en/stable/manual/objects/)
* [Editing Tilesets](https://doc.mapeditor.org/en/stable/manual/editing-tilesets/)
* [Custom Properties](https://doc.mapeditor.org/en/stable/manual/custom-properties/)
* [Using Templates](https://doc.mapeditor.org/en/stable/manual/using-templates/)

## Editing maps
To open a map in Tiled, select _File>Open in Tiled_ and then navigate to the appropriate .tmx file (do NOT open the .json versions of our maps). From the game's main folder, the maps are located in `assets/tilemaps/`.

Once the map is open, you'll want to pick a layer to edit. The layers are listed near the top left of the program. The purpose of each layer is listed below.

### Layers
#### Platforms
The Platforms layer contains all the tiles that make up the game world. You can see all the tiles near the bottom right of the program. The behavior of each tile and how the player can interact with it is defined by the tileset, which you can learn about in the [Editing tilesets](#editing-tilesets) section below. You can learn more about editing the Platforms layer in the [Editing Tile Layers](https://doc.mapeditor.org/en/stable/manual/editing-tile-layers/) section of Tiled's manual.

#### Mobs
The Mobs layer defines the starting positions of all the mobs that will appear in this level. A "mob" is basically anything that moves in a level (e.g. the player, enemies, etc). This is an objects layer, which you can learn more about in the [Working with Objects](https://doc.mapeditor.org/en/stable/manual/objects/) section of Tiled's manual.

All the available mobs can be found in Mobs folder of the Templates panel. Make sure you have the Mobs layer selected, then just drag-and-drop the template you want into the map. To ensure that your mobs don't end up out of bounds, make sure that your mobs don't overlap with any solid tiles.

Here are the currently available types of mobs:

* **Player**: The player's avatar (N.B. There must be precisely one of these in every map.)
* **DinoDog**: A simple enemy which patrols the area around where it spawned. It will turn around either when it gets too far from its spawn, or when it runs into a wall.
  * Custom properties:
    * **range**: The range defines how far DinoDog will walk from its spawn point (in either direction) before it decides to turn around. Note that DinoDogs are affected by ice physics, so they will slide a bit further out of the range when they're on ice. If you would like to disable the range (meaning it will only turn around if it hits a wall), set the range to -1.
    * **goLeft**: If checked, the DinoDog will be moving left when it spawns; otherwise, it'll be moving right.

#### Messages
The Messages layer contains invisible triggers for messages to be shown to the player. This is an objects layer, which you can learn more about in the [Working with Objects](https://doc.mapeditor.org/en/stable/manual/objects/) section of Tiled's manual.

All the available mobs can be found in Messages folder of the Templates panel. Make sure you have the Messages layer selected, then just drag-and-drop the template you want into the map. Once you've placed a message, you can grab the arrow-shaped handholds to resize it. Here are all the available message types:

* **AreaMessage**: This is currently the only type of message. An AreaMessage only appears while the player is standing within the rectangle, and it disappears as soon as they exit.
  * Custom properties:
    * **text**: The text of the message to be displayed

All text fields use the font [Fool](https://arcade.itch.io/fool), which has a fairly limited character set, so you might not be able to use some punctuation (you can see the full character set at that link. In addition, the text fields also support displaying keyboard and gamepad icons; for example, you can do `Press <button_a> to jump!`. All the names of supported characters are listed in [`src/Utils/buttonchars.js`](https://github.com/oxguy3/ktbgame/blob/master/src/Utils/buttonchars.js); you must surround the names with angle brackets (`<>`) to use them. The corresponding icons can be seen in [`assets/fonts/foolplus.png`](https://github.com/oxguy3/ktbgame/blob/master/assets/fonts/foolplus.png) (this image also includes all the Fool font characters, but in a jumbled order).

This system doesn't give the level designer much control yet, so it will likely be expanded in the future. Here are some possible new controls I could add to Tiled (let me know which options you want):

* Messages that stop the game until the player presses a button?
* Messages that appear only once (instead of every time the player re-enters the trigger area)?
* Messages which use a timer to dictate when they disappear?
* Messages with alternately-styled dialog boxes (e.g. one for narrator, one for other characters, etc)?

### Saving and exporting
When you are ready to save the changes you've made to a level, you will need to both save the map and export it. Saving the map is just Command+S/Ctrl+S (or _File>Save_). You will then need to export it as a JSON file. The JSON file should be placed in the same directory (`assets/tilemaps/`) and should have the same name besides the extension (e.g. you should export `level1.tmx` to `level1.json`). You can export with Command+E/Ctrl+E (or _File>Export_). It may ask if you want to replace the existing file – as long as the filename is correct, you can click "Yes".

### Creating new maps
The easiest way to create is a new map is to simply copy an existing .tmx file to use as the basis for your new level. When naming your new .tmx file, please avoid using spaces or unusual/special characters.

In order to play your new level in the game, you will need to add it to the `assets/levels.json` file. Open `levels.json` in a text editor (e.g. Atom, Notepad, TextEdit, etc) and add your level to the `list` array. All the levels in the list must be in quotation marks and separated by commas.

To manually switch levels, you can use the `game.switchLevel(name)` command in the JavaScript console. See [Development basics § Using the JavaScript console](./Development-basics#using-the-javascript-console) for more info.

## Editing tilesets
A tileset is the collection of 32x32 images that make up all the tiles in a map. To open a tileset in Tiled, select _File>Open in Tiled_ and then navigate to the appropriate .tsx file. From the game's main folder, the tilesets are located in `assets/tilesets/`. This game only uses one tileset: `default`. (There is another tileset called `mobs`, but it works a little bit differently and should not be used for normal map tiles).

### Editing existing tiles
Each tile's properties can be edited in the panel on the left side of the program. The Type property does not currently do anything in the game engine, but it does allow you to define a name for each tile, which is nice. Ignore the Probability property; it currently does nothing. There are also several custom properties for our game engine:

* **collides**: If enabled, this tile will function as a platform/wall. If disabled, the player will pass through this tile (it will basically become background decoration).
* **ice**: If enabled, this tile will turn on ice physics and thus be very slippery to walk on.
* **kill**: If enabled, the player will instantly die if they touch this tile.

There will likely be many more custom properties added as game development progresses.

### Adding new tiles
To add new tiles, you will need to create a new 32x32 texture and place it in the `assets/tilesets/default/` directory. The sprite must be a PNG, and it must be named like `X,Y-name.png`, where X and Y are the coordinates where it should appear within the tilesheet, starting from 0. For example, `1,3-dirt.png` would be placed in the 2nd row, 4th column. The 'name' part of the filename will be ignored by our toolset, so you can set it to whatever you like. You can set the X and Y values go as high as you want (within reason); the tilesheet will automatically expand to include all the tiles.

> **Warning:** Once you have started using a particular tile in your maps, you should not change its X and Y coordinates. If you do, you will have to manually update the maps to use the new version of the tile.

Once you have all the individual tiles correctly named within the directory, you'll need to generate the tilesheet. We have a script that combines all the textures into one big tilesheet image, which you can run in the terminal with the command: `npm run make-tilesheet` (as a reminder, you can get to the terminal from GitHub Desktop with _Repository>Open in Terminal_ or _Repository>Open in Command Prompt_).

Once you have run the `make-tilesheet` command, your new tiles should appear in Tiled when you view the .tsx file (you may need to click a "Reload" button or reopen the file for Tiled to update). Now, you need to set all the properties for your new tiles; see the [Editing existing tiles](#editing-existing-tiles) section above for more info.

#### Multiple tilesets
In order to keep things simple, we're only going to use one tileset (the "default" one) for all the ground tiles in this game. If you were going to make a tilesheet other than the "default" one, however, you'd need to specify which tileset you're generating with: `npm run make-tilesheet -- -n "NAME OF TILESET"`.

### Tile collision
Currently, all tiles have a 32x32 square hitbox that covers their entire texture. This means that you should avoid using textures with large transparent sections, as the player will still be able to stand on the transparent parts.

You may notice that Tiled has a feature to edit the collision hitboxes for tiles. However, this feature is not supported by our physics engine; any changes you make to the hitbox will not show up in the game. If you need a custom hitbox, it will have to be specially programmed in.