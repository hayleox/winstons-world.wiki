Here's how you can work on the game, after you have everything installed.

## Learning Git
Git is an extremely popular tool to manage code/assets/etc used by virtually every modern software project. It's basically like Dropbox or Google Drive or whatever, but with more structure – every time any file is changed, you have to "commit" it and give a description of your changes. The master copy of the game lives on GitHub (a popular Git provider which we're using), and everyone has their own working copy on their computer. You can freely mess with your local copy of the game, and not have to worry about breaking it for everyone else until you're ready to commit your changes.

GitHub fortunately has a lot of tools and guides to make Git a lot easier to use. I recommend first following [their Hello World guide](https://guides.github.com/activities/hello-world/) to learn the very basics of Git and how to use GitHub's website, and then do [their tutorial for GitHub Desktop](https://help.github.com/en/desktop/getting-started-with-github-desktop/creating-your-first-repository-using-github-desktop), which is an app that runs on your computer (which you'll need in order to run the game on your computer).

## Running the game server
You can run a test server for the game with these commands in your terminal (access the terminal the same way you did during the "Installing the game" section above).

* `npm run play`: Launches the test server and opens it in your web browser.
* `npm run start`: Launches the test server without opening it in your browser (useful if you already have it open and don't want a second tab).

When the game server is running, it will automatically detect when any changes have been made to the game files and refresh your browser page. If the game fails to start or freezes up, there is probably an error. You can view error messages (which typically appear as red text) in your browser's JavaScript (JS) console. You can quickly open the JS console with a keyboard shortcut; [this guide](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_are_browser_developer_tools#How_to_open_the_devtools_in_your_browser) shows how to do it on every browser and OS.

I will try my best to make to make any error messages intuitive for the types of errors that might be caused by common mistakes in level editing. However, you're seeing something that looks like gibberish, feel free to message me for help.

## Editing maps in Tiled
To open a map in Tiled, select File>Open in Tiled and then navigate to the appropriate .tmx file (do NOT open the .json versions of our maps). From the game's main folder, the maps are located in `assets/tilemaps/`.

Once the map is open, there are currently two layers available for you to edit, which are listed near the top left of the program: Platforms and Events.

### The Platforms layer
The Platforms layer contains all the tiles that make up the game world. You can see all the tiles near the bottom right of the program. The behavior of each tile and how the player can interact with it is defined by the tileset, which you can learn about in the "Editing tilesets in Tiled" section below. You can learn more about editing the Platforms layer in the [Editing Tile Layers](https://doc.mapeditor.org/en/stable/manual/editing-tile-layers/) section of Tiled's manual.

### The Events layer
The Events layer contains invisible objects that control the game's functionality (for example, the player spawn position or triggers for in-game messages). You can learn more about object layers in the [Working with Objects](https://doc.mapeditor.org/en/stable/manual/objects/) section of Tiled's manual. Currently, these types of event objects are supported:

* **PlayerSpawn**: These objects define where the player will appear when they start the level or when they die. This must be a Point object, and there must be precisely one of these in every map (no more, no less). These also should be at least one tile away from any tiles that have collision, or else the player might clip out of bounds.
* **Message**: These objects define a message to be shown to the player in a dialog box. These must be Rectangle objects, and they must have a custom string property "message" that contains the text message you wish to show the player. Currently, the message will only be visible while the player is within the trigger area (the rectangle). This system doesn't give the level designer much control yet, so it will likely be expanded in the future. Here are some possible new controls I could add to Tiled (let me know which options you want):
    * Does this message stop the player's movement until they dismiss it? (yes/no checkbox)
    * Should this message only occur once, or every time the player enters the trigger area? (yes/no checkbox)
    * What is the minimum time this message should remain visible? (number of milliseconds)
    * Are there multiple styles of dialog box we want to use (e.g. one for narrator, one for other characters, etc)?

### Saving and exporting
When you are ready to save the changes you've made to a level, you will need to both save the map and export it. Saving the map is just Command+S/Ctrl+S (or File>Save). You will then need to export it as a JSON file. The JSON file should be placed in the same directory (`assets/tilemaps/`) and should have the same name besides the extension (e.g. you should export `level1.tmx` to `level1.json`). You can export with Command+E/Ctrl+E (or File>Export). It may ask if you want to replace the existing file, to which you can click "Yes".

## Editing tilesets in Tiled
A tileset is the collection of 32x32 images that make up all the tiles in a map. To open a tileset in Tiled, select File>Open in Tiled and then navigate to the appropriate .tsx file. From the game's main folder, the tilesets are located in `assets/tilesets/`.

Each tile's properties can be edited in the panel on the left side of the program. The Type property does not currently do anything in the game engine, but it does allow you to define a name for each tile, which is nice. Ignore the Probability property; it currently does nothing. There are also several custom properties for our game engine:

* **collides**: If enabled, this tile will function as a platform/wall. If disabled, the player will pass through this tile (it will basically become background decoration).
* **ice**: If enabled, this tile will turn on ice physics and thus be very slippery to walk on.
* **kill**: If enabled, the player will instantly die if they touch this tile.

There will likely be many more custom properties added as game development progresses.

To add new tiles, you will need to create a new 32x32 sprite and place it in the directory for your tileset within `assets/tilesets/`. The sprite must be a PNG and it must be named like `X,Y-name.png`, where X and Y are the coordinates where it should appear within the tilesheet, starting from 0. For example, `1,3-whatever.png` would be placed in the 2nd row, 4th column. You'll then need to run `npm run make-tilesheet`. If you are editing a tileset other than the "default" one, you'll need to specify which tileset you're generating with `npm run make-tilesheet -- -n "NAME OF TILESET"`.

Tile collision hitboxes cannot be edited with Tiled; any non-square hitboxes will have to be manually programmed in.

## Editing art assets
Except for tilesets, all images are located in the `assets/images/` folder. For existing images, you can edit them to your heart's content in whatever image editor you like, as long as you do not change the size or file format of the image. If there's a new image you would like to add, it will need to be programmed into the game first.