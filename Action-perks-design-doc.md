# Design
* Configuration will be done using the same methods present for the rest of the mod
* Potion effects will be used to apply effects
* Action types:
 * Apply once to self
 * Apply over time to self
 * Apply permanent to self (likely this will be attributes discussed in #37)
 * Apply on action

   1. Block breaking, Apply to self

   2. Damaging entities, Apply to self or target

   3. Crafting, Apply to self

   4. Taking damage (needs discussion), Apply to self or target


# Tasks
* [ ] Find a better name than 'Action's/Action Perks'
* [ ] Create a 'TaskMaster' to handle everything
* [ ] Create objects to handle the types
* [ ] Ensure everything is persistent between restarts