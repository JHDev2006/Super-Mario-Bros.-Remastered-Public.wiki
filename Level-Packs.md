**Level Packs** are a way for the user to form a complete campaign in a similar manner found in the base game's campaigns.

<div align="center">
<img width="698" height="369" alt="image" src="https://github.com/user-attachments/assets/59ae9dbf-f46b-403f-8fdd-6e269eadb773" />
  <br/>
  <figcaption><i>An example of a completed level pack, "Super Mario Land" Level Pack created by Teteu0904</i></figcaption>
</div>

# pack_info.json **(REQUIRED!!!)**

This section will detail everything that can be included inside a `pack_info.json` file.

## "name"

Indicates the name of the level pack when selecting it in the campaign screen.
> Example: "name": "My awesome pack!"

## "text_colo**u**r"

Indicates how the colour of the named pack, in hex
> Example: "text_colour": "FFFFFF"

## "author"

Indicates who created the level pac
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
