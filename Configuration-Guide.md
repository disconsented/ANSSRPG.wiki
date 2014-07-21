This mod is not designed to work without being configured (Configs are contained within /config/ANSSRPG/
1. Boot Minecraft w/ ANSSRPG to generate the configs
2. Edit main.cfg to suit
`{"Debug Info":false,"Printout items":false,"Printout blocks":false,"Printout entitys":false,"Level Curve":1.6}
{"Skill name":"name","Skill Type":1}
{"Skill name":"name","Skill Type":1}
{"Skill name":"name","Skill Type":1}`
The first line is the main mod settings and must remain in that format, just adjust the values as needed
The last three lines are the skills, you can have as many as you like as long as they are one per line. (The names must be different)
The Skill Type numbers refer to "Archetypes" for each of the skills.
   1 Being Block Breaking (Gating prevents the block from being broken)
   2 Being Damaging Entity's (Gating reduces the incoming damage to the mob to 1)
   3 Being Crafting Items (Gating closes the crafting gui and spits the items onto the ground)
3. Save your changes and open up the perk.cfg file
4. Each line is a different perk
`{"type":"Block","name":"Name","unlock":"Stone","requirementName":["Mining","Smithing"],"requirementLevel":[1,86],"pointCost":1,"description":"Description"}`
At the moment only the first three fields are used (type, name, unlock)
5. Adjust the file to suit, you can have as many perks as you like as long as they are on separate lines with different names. 
   The "type" field refers to which archetype it falls under ("Block", "Entity", "Item") and unlock is the names that are spat out by the registry files
6. Save your changes and open up the a skill config (skillname.cfg)
7. For now these are simple. The first line needs contain what it will give exp for, much in the same way that the perk unlocks work, the second is how much exp will be given for completing the action (positions do matter)
8. Repeat 7. for each of your skills
9. Enjoy, and submit any issues, requests etc onto the issues section of the github :)
