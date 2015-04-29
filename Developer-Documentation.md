Introduction
============

[WordFury](http://wordfury.org/) is an **open source** speed based word falling game. The player must quickly type the words that appear and fall from the top of the screen. They receive points for every correctly typed word and lose points if a word reaches the bottom of the screen. If the players points ever go negative they lose the game. If they can get through most of the word list then they win.

WordFury is developed in HTML5 and uses the [Phaser](http://www.phaser.io/) framework.

WordFury is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

Getting the Code and Requirements
=================================

WordFury uses HTML5 and the Phaser framework and is primarily written in javascript.

In order to get the code, simply fork the repository and you can pull down all the source code. 
The only requirements are taken care of with the included .min.js files (Phaser and a CanvasInput).
However, you can also get Phaser itself here: http://www.phaser.io/download/stable

You might also want to have a server of some kind to run your code on. You can just open the index.html, but its preferred to use a server. An easy way is to install [Python](https://www.python.org/) and use their simple server by calling `python -m SimpleHTTPServer` in the directory with index.html. Check out this [page](http://www.pythonforbeginners.com/modules-in-python/how-to-use-simplehttpserver/) for more info.

General Guidelines
==================

The guidelines are pretty broad at the moment. This is most of the developers first experience with HTML5 and particularly with Phaser. 

The major guidelines are to make sure you keep the overall structure intact.  Please do not submit any code in a pull request that does not function.  Bugs will always occur, but don't submit pull requests with functionality you aren't confident in.

For Javascript guidelines, check out this resource: http://www.w3schools.com/js/js_conventions.asp

For HTML guidelines, checkout out this resource: http://www.w3schools.com/website/web_quality.asp

System Structure
=================

The system follows the standard Phaser template.

The src directory holds everything.

The folders inside of src hold the resources the game needs to load. If you are adding resources make sure they go in the correct folder.

* images: holds all the image resources (backgrounds, buttons, etc).
* sounds: holds all the sound resources (music, sound effects, etc).
* fonts: holds all the font resources (custom fonts)
* wordList: holds the json files that contain the list of words that fall during the game.

In the src folder we also have the index.html and .js files. The two .min.js files are library dependencies (Phaser and a CanvaInput for the textbox). The other files each correspond to a "state" of the game, more detail on that below. 

How to Modify the Game
======================

Each .js file corresponds to a state of the game. For the most part their names give away their purpose. If you want to modify the main menu for example, you would edit MainMenu.js.

The overall flow is this:

The browser loads the index.html file which sets up the framework. The index.html file must specify all of the .js files that will be used. It then starts the framework (creates a game object) and adds the states to the game. It then starts the boot state. 

The boot state is responsible for specifying anything the game needs to know. Basically, it figures out how big the game should render based on the browser / screen and loads any resources needed for preloading. It then transitions to the preload state.

The preload state loads all of the resources we need for the game (sound, images, the word lists). Once its done it transitions to the main menu.

The main menu allows the player to start the game. It allows them to choose options (such as game modes or themes, mute music etc). It transitions to the main game state which is called Game.

When the player wins the GameWin state is turned on, when they lose the GameOver state is turned on.

Given the state structure, adding content is really easy and straight forward. 

If you want to modify an existing state simply open the .js file and go to work. If you want to add more resources, like a sound effect that plays when a word is destroyed, you would: 

1. Add the sound file (mp3 and ogg formats) to the sounds folder 
2. Add the call to load the sound to the preloader state. 
3. Finally, you would modify the game state to play the sound when needed.

If you want to add a state it gets a little more tricky: 

1. Create the .js file and name it what you want the state to be. 
2. Add the .js file to index.html both in the html as a <src> and to the Phaser code that adds the state to the game. 
3. Now you can actually code the state in the .js file.
4. Figure out what state should transition to your state and make the changes there. For example, if you wanted to add a harder difficulty or a different mode you could create a state called GameHard.js and then add a button to the main menu (MainMenu.js) that would start the gamehard state instead of the game state.

There is one major "gotcha" worth mentioning. Most browsers will try to cache files to make themselves load pages faster. This isn't a big deal for WordFury **except** if you are modifying the word list. Since the word list is a json file it is automatically cached by most browsers. Simply clear your cache each time you make changes to the word list. This isn't too big of a deal because you can just clear the cache once you've added a lot of words to the list. You can also add your own new word list json files and for testing purposes just change the name each time.

Learning Phaser
===============

The code is javascript, but since it uses the Phaser framework, familiarity with Phaser is key (and probably more important than knowing javascript).

The Phaser website has plenty of examples and tutorials that can be found at https://phaser.io/learn and http://www.phaser.io/examples.

Additionally, the code has rather verbose comments that should help show what is going on to newcomers.

Contributing
============

WordFury a open source game and is released under the GNU General Public License. See <http://www.gnu.org/licenses/> for more information. We welcome any and all contributors!

If you discover a bug please add it to the issue tracker link. If you want to discuss potential features check out our mailing list [thread](https://groups.google.com/forum/#!topic/wordfury-users/YQ3miptyBTg).

If you want to fix a bug or add a feature please fork the repo and submit a pull request. We will check it out and (more likely than not) add it if its cool and fits into the phaser framework.

If you are unsure of how to use the issue tracker, check out https://guides.github.com/features/issues/

We also have a mailinglist (googlegroup) located here: https://groups.google.com/forum/#!forum/wordfury-users.

We also have a website where you can play the game and get helpful information: http://wordfury.org/



