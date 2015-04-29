Introduction
============

WordFury is a speed based word falling game. The player must quickly type the words that appear and fall from the top of the screen. They receive points for every correctly typed word and lose points if a word reaches the bottom of the screen. If the players points ever go negative they lose the game. If they can get through the entire wordlist then they win.

WordFury is developed in HTML5 and uses the phaser framework. The code is structured following the phaser template. 

General Guidelines
==================

The guidelines are pretty broad at the moment. This is most of the developers first experience with HTML5 and particularly with phaser. 

The major guidelines are to make sure you keep the overall structure intact.  Please do not submit any code in a pull request that does not function.  Bugs will always occur, but don't submit pull requests with functionality you aren't confident in.

For Javascript guidelines, check out this resource: http://www.w3schools.com/js/js_conventions.asp

For HTML guidelines, checkout out this resource: http://www.w3schools.com/website/web_quality.asp

System Structure
=================

The system follows the standard phaser template.

The src directory holds everything all of the javascript files.

The folders hold the resources the game needs to load. If you are adding resources make sure they go in the correct folder.

images: holds all the image resources (backgrounds, buttons, etc).
sounds: holds all the sound resources (music, sound effects, etc).
fonts: holds all the font resources (custom fonts)
wordList: holds the json files that contain the list of words that fall during the game.

In the src folder we also have the index.html and js files. The two minified js files are library dependencies. The other files each correspond to a "state" of the game. 

How to Modify the Game
======================

Each js file corresponds to a state of the game. For the most part their names give away their purpose. If you want to modify the main menu for example, you would edit MainMenu.js.

The overall flow is this:

The page loads the index.html file which sets up the framework. The index.html file must specify all of the js files that will be used. It then starts the framework (creates a game object) and adds the states to the game. It then starts the boot state. 

The boot state is responsible for specifying anything the game needs to know. Basically, it figures out how big the game should render based on the browser / screen and loads any resources needed for preloading. It then transitions to the preload state.

The preload state loads all of the resources we need for the game (sound, images, the word lists). Once its done it transitions to the main menu.

The main menu allows the player to start the game. It transitions to the main game state which is called Game.

When the player wins the GameWin state is turned on, when they lose the GameOver state is turned on.

Given the state structure, adding content is really easy and straight forward. 

If you want to modify an existing state simply open the js file and go to work. If you want to add more resources for example, like a sound effect that plays when a word is destroyed you would: add the sound file (mp3 and ogg formats) to the sounds folder and then add the call to load the sound to the preloader state. Finally, you would modify the game state to play the sound.

If you want to add a state it gets a little more tricky. First create the javascript file and name it what you want the state to be. Next add the js file to index.html both in the html as a <src> and to the phaser code that adds the state to the game. Next code your state. Next you would need to figure out what state should transition to your state and make the changes there. For example, if you wanted to add a harder difficulty or a different mode you could create a state called GameHard.js and then add a button to the main menu that would start the gamehard state instead of the game state.

Learning Phaser
===============

The code is javascript, but since it uses the phaser framework, familarity with phaser is key (and probably more important than knowing javascript).

The phaser website has plenty of examples and tutorials that can be found here: https://phaser.io/learn

Additionally, the code has rather verbose comments that should help show what is going on to newcomers.

Contributing
============

If you discover a bug or think a feature would be cool, please add it to the issue tracker link.

If you want to fix a bug or add a feature please fork the repo and submit a pull request. We will check it out and (more likely than not) add it if its cool and fits into the phaser framework.

We also have a mailinglist (googlegroup) located here: https://groups.google.com/forum/#!forum/wordfury-users.

We also have a website where you can play the game and get helpful information: http://wordfury.org/



