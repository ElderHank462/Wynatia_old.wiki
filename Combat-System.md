The combat system codebase will eventually drive the functionality of all objects that participate in or are affected by combat including the player, npcs, and the environment. At the moment, though, there is no NPC combat functionality and what environmental destruction is implemented is only for debugging purposes (the code is not intended for release).

## Player
The player combat code's central component is the **PlayerCombatAgent** script. This script handles combat input, animation (including attacking and sheathing), and weapon cooldowns. The PlayerCombatAgent does not directly deal damage to targets of the player's attacks, it instead triggers animations or otherwise moves damagetriggers attached to the player's weapon. For detailed documentation on the PlayerCombatAgent script, look [here](https://github.com/ElderHank462/Wynatia/wiki/PlayerCombatAgent).

The PlayerCombatAgent is currently designed to rest on its own script as a child of the player camera, but this can easily (and will likely) be changed in the future.

Dependencies
* PlayerInput component (no required location)
* Three **containers** (see below) as children: one named "mainHandContainer", one named "offHandContainer", and one named "rangedContainer"
* PlayerEquipment script (no required location)
* ReticleController script (no required location)

### Containers
In the context of the combat system a container is an empty gameobject with an animator component that manages attack, resting, and sheathe/unsheathe animations. All containers should be parented (either directly or indirectly) to the player camera to ensure that the player's weapons face the way the player is looking and don't get left out of frame. Weapons that the player has equipped get instantiated as children of containers.

Containers currently have functionality for adapting animation speed to different draw times for ranged weapons only, but it will likely be necessarily to build out the animation for both melee and ranged weapons to accommodate different animations for radically different weapons such as daggers and warhammers or slings and bows.


## System-Wide Components
