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
Some scripts and other assets are used by more than one of the three combat-participating groups (player, npcs, and environment/destructible objects). These include weapon scriptable objects, damage triggers, projectile and hit behavior scripts, and health bars, among other things. These general purpose components are detailed below.

### Weapon Scriptable Objects
There are three different scriptable object types used to define parameters of individual weapons: one for ranged weapons, one for ammunition, and one for melee weapons.

These scriptable objects contain parameters for base damage, cooldown times, power attack multipliers (for melee weapons), draw times (for ranged weapons), and other parameters (that aren't yet fully fleshed out or implemented).

### Damage Triggers
A script placed on a gameobject with a trigger collider on it. The script has certain parameters that affect how it deals damage to IDamageable components.

### Health Bars
Health bars are UI elements that show how much health an enemy, object, or the player has left and provide visual feedback when a target takes damage. The player also has a health bar; a primary difference between the player's health bar and other objects/creature's health bars is that the player's is rendered in screen space while other health bars are rendered in world space as billboards.

### Projectiles and Hit Behaviors
A projectile script controls a projectile's collision enabling and disabling and triggers the behavior outlined in a hit behavior script (aka a script that implements the ILaunchable interface).