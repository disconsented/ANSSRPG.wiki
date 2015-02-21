# ANSSPRG Guide

## Installation 
ANSSRPG installs like any other Forge mod.
     
However, those who are unfamiliar with installing Forge mods can follow these steps.

1. Install Minecraft Forge [http://www.minecraftforge.net/wiki/Installation/Universal]

2. Insert ANSSRPG into the /mods/ folder created by Minecraft Forge

3. Configure ANSSRPG (It will crash if not properly configured)

If you encounter any problems, try running your configuration through http://jsonlint.com/ .

Note: There will eventually be pre-configured packs available (including valid default values).
 
## Configuration
 
The Default Skill and Perk configurations will look like http://pastebin.com/9qspTNAa (Skills) and http://pastebin.com/e6UZ3TWC (Perks).
 

```javascript
  "blocks": [
    {
      "exp": [
        {
          "xp": 0,
          "name": "default_name"
        },
        {
          "xp": 0,
          "name": "default_name"
        }
      ],
      "name": "default_skillname"
    },
    {
      "exp": [
        {
          "xp": 0,
          "name": "default_name"
        },
        {
          "xp": 0,
          "name": "default_name"
        }
      ],
      "name": "default_skillname"
    }
  ]
```

```javascript
  "blocks": [
    {
      "exp": [
        {
          "xp": 0,
          "name": "default_name"
        },
        {
          "xp": 0,
          "name": "default_name"
        }
      ],
      "name": "default_skillname"
    }
  ],
```

```javascript
  "blocks": [
  ],
``` 
 
Looking at the two configurations, they split into sections (blocks, entities, items) and each of these indicate the type of Skill or Perk. You can have as many of each as you’d like.

Notice how I broke it down into 3 sections of code, this is to show that you can have varying amounts of skill and perks. You only need to copy and paste and then fill out the fields ith your values.

With the Skills Configuration, there are only 3 types of fields that you would adjust.

		1 – Name (This is what you are going to name your skill, these need to be unique from one another)
		
		2 – Action (This value can be 1 of 5 things; HAVE, DONT, LEVEL_EQUALS, LEVEL_GREATER, & LEVEL_LESS)
		
		3 – XP (This is the amount of Experience gained for completing the associated action.)
 
You will need the names from the registry writing function of the DisconUtils mod, found here: https://github.com/disconsented/DisconUtils
 
Perks are very similar, in that they follow the same requirements as before, however the fields are a little more difficult. There are 4 fields to complete:

		1 – Action (This value can be 1 of 5 things; HAVE, DONT, LEVEL_EQUALS, LEVEL_GREATER, LEVEL_LESS)

		2 – Name (This is the name of the skill.)

		3 – extraData (This is the level of which the character can or cannot perform the skill)

		4 – pointCost (How many points it costs to perform the skill.)

For action, here is some useful information.

•     `HAVE` checks to see if the entry is available (Do you have it, or not?).

•     `DONT` checks to see if the entry name is not present (Do you not have it.).

•     `LEVEL_EQUALS` checks to see if the skill referred to in the name field’s is equal to what is in the extraData field.

•     `LEVEL_GREATER` checks to see if the skill referred to in the name field’s level is greater than what is in the extraData field.

•     `LEVEL_LESS` checks to see if the skill referred to in the name field’s level is less than what is in the extraData field.

## Usage
ANSSRPG currently has two commands

1. `perk`

 * `list current`

    * Will list the senders current perks

 * `list all`

    * Will list all the `perkSlugs` found in the game

 * `obtain [perkSlug]`

    * Will attempt to obtain the perk associated with its slug

 * `getinfo [perkSlug]`

    * Will get the info for the perk

 * `convertpoints [int]`

    * Will convert X minecraft levels into perk points


2. `skill`

 * Just returns your skill level info