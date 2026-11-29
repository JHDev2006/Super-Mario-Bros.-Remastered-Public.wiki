# Entity Metadata
As mentioned [here](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Variation-Keys#metadata-26w21a-exclusive), metadata variations allow me to provide a generic way for supplying extra entity variations, based on certain values.

## Usage
Entity Metadata variations are defined similarly to [config variations](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Variation-Keys#config), with needing to first define the metadata type, and then in another object ({}), defining the values for that metadata type.

```
{
    "variations": {
        "Metadata:BlockType": {
            "Default": {"source": "Hello.png"},
            "Question": {"source": "How are you.png"}
        }
    }
}
```

## Entity Metadata Values
Heres a list of all the predefined ones currently in game.

### BlockType (Empty Block)
used by empty blocks to determine what its original block type was
- Value Name - `"Metadata:BlockType"`
- Default Value - `"Default"`
- Possible Values - `"Question"`, `"Brick"`, `"Turn"`
- Allows Links - `true`

### HammerType (Hammer Projectiles)
used by hammers to determine who threw it
- Value Name - `"Metadata:HammerType"`
- Default Value - `"Default"`
- Possible Values - `"HammerBro"`, `"Bowser"`
- Allows Links - `true`

### IsBowserBro (Bowser Flames, Hammers)
used by the projectiles thrown by bowser, to determine if its Bowser's Brother, or not.
- Value Name - `"Metadata:IsBowserBro"`
- Default Value - `"false"`
- Possible Values - `"true"`, `"false"` (**STRINGS** NOT BOOLEANS!!!!)

### Item (Lakitu)
used for lakitu, to determine what item he's throwing.
- Value Name - `"Metadata:Item"`
- Default Value - `"Spiny"`
- Possible Values - Whatever the entity scene path is, without the path / file extention (`res://Scenes/Prefabs/Entities/Enemies/Spiny.tscn` = "Spiny")

### WingType (Wing Sprites)
used by koopas to determine who currently has wings
- Value Name - `"Metadata:WingType"`
- Default Value - `"Default"`
- Possible Values - `"GreenKoopa"`, `"GreenKoopaHori"`, `"RedKoopa"`
- Allows Links - `true`

# Level Metadata
As mentioned [here](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Level-Theme-Changer#level-metadata), level metadata is unique, in that it can be defined per level, to then be used by other .json files, its nearly exactly the same usage wise as Entity Metadata, but with a different name, and requiring it to be set in the [Theme Changer](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Level-Theme-Changer)

```
"variations": {
    "LevelMetadata:"BGType": {
        "Default": {"source": "Overworld.png"},
        "Waterfall": {"source": "Waterfall.png"}
    }
}
```