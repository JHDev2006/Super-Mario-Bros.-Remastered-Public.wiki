# Intro
The `Theme Changer` allows you to edit and set various properties retaining to the current level. These can be defined via the existing variation system, as seen [here](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Variation-Keys), these properties will also affect any other variation for that current level, once set.

# Usage

To use this, create a new .json file in the root of your resource pack (the same folder that contains `pack_info.json`, called `themes.json`, in there, define the variations as you would any other .json file:
```
"variations": {
    "SMB1": {
        "World1": {
            "Level1": {}
        }
    }
}
```

From here, once you've reached the desired variation, you simply add in your values, into the base {} (the same place where you would add `"source": "FilePath"`)

Not defining a specific property, will not change it in game, and will simply leave it as it was, in the level. You can leave the {} completely blank, to leave the level untouched, if you need to.

An example json to set the World 1 overworld levels to be a Desert:

```
"variations": {
    "World1": {
        "Overworld": {"theme": "Desert}
    }
}
```

> Note - Using variations that will be changed by the theme changer, IN the theme changer, will require a full reset of the level to see changes, once applied.

Most values here are strings, which are not hardcoded into the game, meaning that it is possible to set these properties to other values, allowing for you to create things such as custom themes for specific levels.

# Properties
The properties of a level that can be modified by the Theme Changer are:

## Themes

### Theme
Sets the current theme for the level, Can be any value.
- Key Name: `"theme"`

- Intended Values - `"Overworld"`, `"Underground"`, `"Desert"`, `"Snow"`, `"Jungle"`, `"Beach"`, `"Garden"`, `"Mountain"`, `"Skyland"`, `"Autumn"`, `"Pipeland"`, `"Space"`, `"Underwater"`, `"Volcano"`, `"GhostHouse"`, `"Castle"`, `"CastleWater"`, `"Airship"`, `"Bonus"`

### Time
Sets the current time of day for the level, Can be any value.
- Key Name: `"time"`

- Intended Values - `"Day"`, `"Night"`

- Example of a custom time using a custom theme:

```
"variations": {
    "SMB1": {
        "World6": {
            "Level4": {"theme": "CustomArea", "time": "CustomCloudy"}
        }
    }
}
```
## Music

### Music
Sets the music to be played for the level (requires a .json file of the same name: (`"Song1"` = "Song1.json" used))
- Key Name: `"music"`

- Intended Values - `"Overworld"`, `"Underground"`, `"Desert"`, `"Snow"`, `"Jungle"`, `"Beach"`, `"Garden"`, `"Mountain"`, `"Skyland"`, `"Autumn"`, `"Pipeland"`, `"Space"`, `"Underwater"`, `"Volcano"`, `"GhostHouse"`, `"Castle"`, `"CastleWater"`, `"Airship"`, `"Bonus"`

### Extra Music
Sets the music to be played for the level, if "Extra BGM" is enabled in the audio settings
- Key Name: `"extra_bgm"`
- Intended Values - (Same as Above.)

## Background

### Primary BG
Sets the type of sprite used for the primary layer of the background (Hills / Bush)
- Key Name: `"primary_bg"`
- Possible Values - `0` (Hills.json), `1` (Bush.json)

### Secondary BG
Sets the type of sprite used for the secondary layer of the background (Trees / Mushrooms)
- Key Name: `"secondary_bg"`
- Possible Values - `0` (None), `1` - (Mushrooms.json), `2` - (SecondaryTrees.json)

### Particles
Sets the particles to be used in the background
- Key Name: `"particles"`
- Possible Values - `0` (None), `1` - (Snow.json), `2` - (Leaves.json), `3` - Ember (Ember.json)

### Liquid
Sets the visual liquid layer used in the level
- Key Name: `"liquid"`
- Possible Values - `0` (None), `1` - (Water), `2` - (Lava), `3` - (Poison)

## Level Metadata
Level Metadata allows you to add extra information to the current level, to allow it be used as variations in other .json files. For example, this can be used to cleanly create unique backgrounds for specific levels, without having to use a combination of World, Campaign and Level variations.

More information about this can be found [here](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Metadata-Variations#level-metadata).

- Key Name: `"metadata"`
- Usage: `"metadata": {"RandomValueName": "Value"}`
- Example: `"metadata": {"BGType": "Waterfall"}`