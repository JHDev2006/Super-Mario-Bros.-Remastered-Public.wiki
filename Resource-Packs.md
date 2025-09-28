# Overview
Resource packs are a way of replacing or extending assets in game, to customize the games appearance, sounds, animations and values.
<div align="center">
  <img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/e28afd48-44be-4b8f-8466-7475d0d3d4c8" />
</div>

## Basic Features

They're very simple to setup, and just require you to replace files contained within a folder. Anything inside that folder will be loaded instead of the original games assets, If you don't want something to change, just delete it from the resource pack folder, it wont be overwritten.

You can also have multiple resource packs loaded at once, so feel free to make smaller, more modular packs, that people can mix and match with!

## Advanced Features
Resource packs aren't limited to simple replacements, you can also:
* Add in extra variations, depending on game state.
* Edit / Add-in extra animations for entities to use, allowing for more detailed / expressive animations
* Edit in-game values, allowing you to tweak entity behaviour / physics.

This is all possible, by editing the in-game .JSON files, which is what defines animations, variations and values.


***

# File Structure
Resource Packs are structured exactly the same as the "Assets" folder in the root folder of the source code. So you can simply use the source code as reference for where files need to be. 
> There is also a handy template we've made, that includes all in-game assets, that allows you to simply get making, by just replacing the files in there.
>**(Make sure to delete any unchanged files / folders, once it's finished!)**


_**The structure is as follows:**_

## Pack Data
* `ROOT/pack_info.json` - The base pack info file, VERY IMPORTANT TO INCLUDE, this is where you define the packs name, description, and who its made by. (this is also what the game searches for, when looking for resource packs, so if your pack isnt showing up, you probably forgot this.

* `/icon.png / icon.gif` - The packs icon shown in the settings menu, if you want it to be animated, you can use a gif, instead of a png. 
_(can be any size you want, but 16x16 - 64x64 is recommended.)_

* `/config.json` - a customizable config file, which can be edited in game, allowing you to further customize how resource packs are used.

## Assets

* `/Sprites/` - the root sprites folder, this is also where the json files are for the sprites, alongside some player character data.
* `/Audio/` - the root audio folder, this is where all your music and sound effects go

* `/Audio/BGM/` - the music folder, place all your music files in here
* `/Audio/SFX/` - the sound effects folder, place all your sound effects in here
***

# JSON's

JSON files are the way that the game stores sprite animations alongside various properties and variations based on the game state (Level Theme, Time of Day, Current Campaign, etc)

Resource packs allow you to override these JSON files that are loaded, to provide your own custom animations + extra variations.

I **HIGHLY** recommend going and learning about how JSON's represent and store data before proceeding, it doesnt require any coding knowledge, and is quite easy to wrap your head around, once you understand the basics

> I recommend this guide on learning how JSONs work. (https://www.w3schools.com/js/js_json.asp)


## Root Keys
JSON files are split up into 3 root keys: "properties", "variations", and "animations".
> **ALL JSONs REQUIRE a variations root key, otherwise the game will not know where to look for its target asset!**

* "properties" is used on a global scale to modify any variable inside an entity's script, you can view which ones are there inside the source code. I ain't writing down every single variable for every single entity lol, do it yourself.

* "variations" is used to define the different variations and styles used by sprites, there are many different variations to choose from, and a full list can be found [here](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Variation-Keys).

* "animations" is used to define the various animations the entity can use. The player specifically has a few extra animations, which can be optionally added into the json file, however they are purely optional, and the player will use other animations if the optional animation in question, isnt available.

### Properties
Changing properties of an entity is quite easy, and is done by having the variable name be its key, with the value you want it to change to being its value.

> Example - `"properties": { "can_air_turn": true, "JUMP_HEIGHT": 500 }` - allows the player sprite to turn while in the air, and makes the player jump SUPER high.


### Variations
Defining a variation is also super simple, and can allow for MANY different ideas, you can have multiple variations nested inside each other, in any order, and have certain variations link to others of the same type.

There are many variations to choose from, the full list / usage can be found [here](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Variation-Keys).

> Example - `"variations": { "Overworld": { "source": "Goomba.png", "rect": [0, 0, 32, 16] } }`





