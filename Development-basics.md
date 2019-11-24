Here's how you can work on the game, after you have everything installed.

**Table of Contents**

* [Learning Git](#learning-git)
* [Running the game server](#running-the-game-server)
* [Editing maps and tilesets](#editing-maps-and-tilesets)
* [Editing art assets](#editing-art-assets)

## Learning Git
Git is an extremely popular tool to manage code/assets/etc used by virtually every modern software project. It's basically like Dropbox or Google Drive or whatever, but with more structure – every time any file is changed, you have to "commit" it and give a description of your changes. The master copy of the game lives on GitHub (a popular Git provider which we're using), and everyone has their own working copy on their computer. You can freely mess with your local copy of the game, and not have to worry about breaking it for everyone else until you're ready to commit your changes.

GitHub fortunately has a lot of tools and guides to make Git a lot easier to use. I recommend first following [their Hello World guide](https://guides.github.com/activities/hello-world/) to learn the very basics of Git and how to use GitHub's website, and then do [their tutorial for GitHub Desktop](https://help.github.com/en/desktop/getting-started-with-github-desktop/creating-your-first-repository-using-github-desktop), which is an app that runs on your computer (which you'll need in order to run the game on your computer).

## Running the game server
You can run a test server for the game with these commands in your terminal (access the terminal the same way you did during the "Installing the game" section above).

* `npm run play`: Launches the test server and opens it in your web browser.
* `npm run start`: Launches the test server without opening it in your browser (useful if you already have it open and don't want a second tab).

When the game server is running, it will automatically detect when any changes have been made to the game files and refresh your browser page. If the game fails to start or freezes up, there is probably an error. You can view error messages (which typically appear as red text) in your browser's JavaScript (JS) console. You can quickly open the JS console with a keyboard shortcut; [this guide](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_are_browser_developer_tools#How_to_open_the_devtools_in_your_browser) shows how to do it on every browser and OS.

I will try my best to make to make any error messages intuitive for the types of errors that might be caused by common mistakes in level editing. However, you're seeing something that looks like gibberish, feel free to message me for help.

## Editing maps and tilesets
See [Using Tiled](./Using-Tiled).

## Editing art assets
Except for tilesets, all images are located in the `assets/images/` folder. For existing images, you can edit them to your heart's content in whatever image editor you like, as long as you do not change the size or file format of the image. If there's a new image you would like to add, it will need to be programmed into the game first.