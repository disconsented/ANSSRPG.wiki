# ANSSPRG Guide

## Installation 
ANSSRPG installs like any other Forge mod.
     
However, those who are unfamiliar with installing Forge mods can follow these steps.

1) Install Minecraft Forge [[Link]](http://www.minecraftforge.net/wiki/Installation/Universal)

2) Insert ANSSRPG into the /mods/ folder created by Minecraft Forge

3) Configure ANSSRPG (It will crash if not properly configured)

## Configuration

If you encounter any trouble run your config through http://jsonlint.com/

There will eventually be config packs (including valid default configs) 

Your default Skill and Perk configs will look like http://pastebin.com/9qspTNAa and http://pastebin.com/e6UZ3TWC respectively

As you can see each of the two configs are split into sections (blocks, entites, items) each of these essentially indicate the type of Skill/Perk they are.
You can have as many of them as you like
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

These three sections of code show how you can have variable amount of skills and perks
From here you will need to fill out the fields

Within skills there are only 3 different field types you will be adjusting
1. "name": "default_skillname"
This is what you are going to name your skill, these need to be unique
2. "name": "default_name"
"default_name" here refers to a thing (refer to https://github.com/disconsented/ANSSRPG/wiki/Vanilla-Registry-Names) that will be used within the skill. For example "dirt" would award the associated amount of XP once the action was completed
3. "xp": 0,
Here is where you specify the amount of XP gained for completing the associated action

You will need to get the names from the registry writing function of the DisconUtils mod https://github.com/disconsented/DisconUtils

Perks are similar as they follow mostly the same requirements as before however the requirements field is more complicated

1.  "action": "HAVE"
This can be replaced with 1 of 5 things (HAVE, DONT, LEVEL_EQUALS, LEVEL_GREATER, LEVEL_LESS)

HAVE checks to see if the the entry in the name field (the slug for the perk) is present

DONT checks to see if the then entry for the name field is NOT present

LEVEL_EQUALS checks to see if the skill referred to in name field's level equals what is in extraData

LEVEL_GREATER checks to see if the skill referred to in name field's level is greater than what is in extraData

LEVEL_LESS checks to see if the skill referred to in name field's level is less than what is in extraData

2. "name": "skill_name"

This normally either should be a Perk Slug or Skill name

3. "extraData": "6"

Not used (current) outside LEVEL_...

"pointCost": 0


## Usage
ANSSRPG currently has two commands

1. perk

*list current

Will list the senders current perks

*list all

Will list all the perkSlugs found in the game

*obtain [Perk Slug]

Will attempt to obtain the perk associated with its slug

*getinfo [Perk Slug]

Will get the info for the perk

*convertpoints X

Will convert X minecraft levels into perk points


2.Skill

Just returns your skill level info
