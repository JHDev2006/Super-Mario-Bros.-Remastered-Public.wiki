**Level Packs** are a way for the user to form a complete campaign in a similar manner found in the base game's campaigns.

<div align="center">
<img width="698" height="369" alt="image" src="https://github.com/user-attachments/assets/59ae9dbf-f46b-403f-8fdd-6e269eadb773" />
  <br/>
  <figcaption><i>An example of a completed level pack, "Super Mario Land" Level Pack created by Teteu0904</i></figcaption>
</div>

# Template

A **Level Pack** template can be found [here](https://github.com/user-attachments/files/36335106/LevelPackTemplate.zip)

For an example of a finished **Level Pack**, check out [Super Mario Land](https://gamebanana.com/mods/678585) by [Teteu0904](https://gamebanana.com/members/4814693)

# icon.png **(REQUIRED!!!)**

The icon used in the campaign menu.

# pack_info.json **(REQUIRED!!!)**

This section will detail everything that can be included inside a `pack_info.json` file.

## "name"

Indicates the name of the level pack when selecting it in the campaign screen.
> Example: "name": "My awesome pack!"

## "text_colo**u**r"

Indicates how the colour of the named pack, in hex.
> Example: "text_colour": "FFFFFF"

## "author"

Indicates who created the level pack.
> Example: "author": "JoePapa"

## "description"

Displays a brief description of your pack, **not currently used.**
> Example: "description": "A really neat description that you wouldn't see in game, yet"

## "difficulty"

Displays the rating of your pack, **not currently used.**
> Possible Values: [0 to 4]

> Example: "difficulty": 3

## "resource_pack"

Indicates what resource pack to automatically load once the player starts the pack

The specified pack must be included in the player's `resource_packs` folder otherwise it will not load, set it to `null` if you don't want such behavior.
> Example: "resource_pack": "The Folder Name of My Awesome But Really Long Titled Resource Pack"

## "number_of_worlds"

Indicates the amount of worlds are in the level pack, can be however long you desire
> Example: "number_of_worlds": 8

## "levels_per_world"

Indicates the amount of levels are in a given world, in order (so the first number listed is for the first world and so on.)
> Example: "levels_per_world": [1,2,2,2,2,3,3,4]

## "world_themes"
Indicates what icon to use when selecting a world on the level select, uses the [theme](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Level-Theme-Changer#theme) and [time](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Level-Theme-Changer#time) values
> An example can be found below
```
    "world_themes": [
        ["Overworld", "Day"],
        ["Desert", "Day"],
        ["Snow", "Day"],
        ["Jungle", "Day"],
        ["Desert", "Night"],
        ["Snow", "Night"],
        ["Jungle", "Night"],
        ["Overworld", "Night"]
    ],
```

## "level_icons"
Indicates what icon to use when selecting a level after selecting a world.
<div align="center">
<img width="640" height="598" alt="image" src="https://github.com/user-attachments/assets/db1a69cb-76cb-424a-bc2a-069883929336" />
  <br/>
  <figcaption><i>An image explaining how level icons work, Created by DawnLR</i></figcaption>
</div>

> An example can be found below
```
    "level_icons": [
			[
				["day", [0, 0]]
			],
			[
				["day", [0, 2]],
				["day", [3, 1]]
			],
			[
				["day", [0, 0]],
				["day", [0, 1]]
			],
			[
				["day", [0, 1]],
				["day", [0, 5]]
			],
			[
				["night", [0, 1]],
				["night", [0, 3]]
			],
			[
				["night", [0, 0]],
				["night", [0, 2]],
				["night", [1, 1]]
			],
			[
				["night", [0, 3]],
				["night", [0, 4]],
				["night", [1, 2]]
			],
			[
				["night", [0, 1]],
				["night", [0, 3]],
				["night", [2, 0]],
				["night", [1, 6]]
			]
		],
```
## "levels"

Indicates what levels should be used, in order.
> An example can be found below
```
    "levels": [
        "1-1.lvl",
        "TwoDashOne.lvl",
        "Two Dash Two!.lvl",
        "3-1.lvl",
        "3-2.lvl",
        "4-1.lvl",
        "4-2.lvl",
        "The 8th level of this pack also called 5-1.lvl",
        "5-2.lvl",
        "6-1.lvl",
        "6-2.lvl",
        "6-3.lvl",
        "7-1.lvl",
        "7-2.lvl",
        "7-3.lvl",
        "8-1.lvl",
        "8-2.lvl",
        "8-3.lvl",
        "The final level you can tell because its the last one.lvl"
    ]