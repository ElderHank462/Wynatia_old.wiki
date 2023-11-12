A component of the [combat system](https://github.com/ElderHank462/Wynatia/wiki/Combat-System).

### Variables
`[SerializeField] private PlayerInput playerInput`
A reference to the PlayerInput component that comes with Unity's input system. This component is found on the player gameobject. Assigned in AssignReferences().

`public GameObject mainHandContainer;`
The container (see [Combat](https://github.com/ElderHank462/Wynatia/wiki/Combat-System) for explanation on what a container is) for two handed melee weapons and single handed weapons equipped to the main hand. The weapon containers are assigned manually in the inspector.

`public GameObject offHandContainer;`
The container for single handed melee weapons equipped to the off hand. The weapon containers are assigned manually in the inspector.

`public GameObject rangedContainer;`
The container for ranged weapons. The weapon containers are assigned manually in the inspector.

`public GameObject ammunitionContainer;`
The container for ranged weapon ammunition that is being or has been drawn.

`Animator mainHandAnimator;
Animator offHandAnimator;
Animator rangedAnimator;`
Animators for the different weapon containers. Assigned in AssignReferences().

`public AnimationClip readyRangedWeaponAnimationClip;`
The animation clip that plays when the player readies their ranged weapon. Used for the purposes of setting animator speed for different weapon draw times. Assigned in the inspector.

`DamageTrigger mainHandDamageTrigger;
DamageTrigger offHandDamageTrigger;`
The damage trigger scripts for the main and off hand weapons respectively.

`public bool weaponSheathed = true;`
Is/are the weapon(s) that the player has equipped sheathed or unsheathed. This applies to all weapons the player has equipped (if the player is dual wielding melee weapons, for instance, they are either both sheathed or both unsheathed, not one or the other). Assigned in SheatheUnsheathe() and Setup().

`public int mainHandDamage;
public int offHandDamage;
public int rangedDamage;
public float mainHandPowerAttackDamageMultiplier;
public float offHandPowerAttackDamageMultiplier;
public float mainHandCooldownTime;
public float offHandCooldownTime;
public float rangedCooldownTime;
public float mainHandPowerAttackCooldownMultiplier;
public float offHandPowerAttackCooldownMultiplier;`
Variables to store the damage values of the currently equipped weapons to keep code concise by avoiding referencing PlayerEquipment.

`[SerializeField] private TextMeshProUGUI ammunitionDisplay;`
A TextMeshProUGUI that displays the players current ammunition and its quantity. Assigned in inspector.

`float mainHandRechargedTime = 0;
float offHandRechargedTime = 0;
float rangedRechargedTime = 0;`
Private variables that store the game time at which the respective weapon cooldown will complete.

`private PlayerEquipment playerEquipment;`
Used heavily for retrieving information stored in weapon scriptable objects. Assigned in AssignReferences().

`ReticleController reticleController;`
Used to change the reticle depending on whether the player's weapon is on cooldown or not. Assigned in AssignReferences().

`[SerializeField] float ammunitionAppliedForce = 7f;`
The amount of force applied to the rigidbody component of ranged ammunition when it is fired. Assigned in inspector.

### Functions
**Start()**
* return type void
* Called once, on the first frame the script is awake
* Sets the playerInput, playerEquipment, and reticleController variables.
* Sets up combat input callbacks
* Assigns weapon container's respective animators with GetComponent

**Setup()**
* return type void
* Called once, after PlayerEquipment has performed LoadEquipment()
* Recalls the sheathe state of the player's weapons from ES3
* Calls UpdateCombatAgentVariables() and UpdateAnimators()

**OnApplicationQuit()**
* return type void
* Called once, when the player has quit the standalone or exited playmode in the editor
* Saves the player's weapon(s) sheathe state in ES3

**SheatheUnsheathe()**
* return type void
* Called via player input, when player presses "Sheathe Weapon" key
* Inverts the weaponSheathed parameter
* Calls UpdateCombatAgentVariables() and UpdateAnimators()

**UpdateCombatAgentVariables()**
* return type void
* Called by other functions: Setup(), SheatheUnsheathe(), M_MainAttack(), M_OffAttack(), M_MainPowerAttack(), M_OffPowerAttack(), PlayerEquipment.OffToMainHand(), PlayerEquipment.InstantiateWeapon(), PlayerInventory.OnInventory()
* Assigns mainHandDamageTrigger and offHandDamageTrigger using GetComponentInChildren<>() (which returns null if no DamageTrigger is found)
* Sets damage variables, cooldown variables, draw time (for ranged weapons), and damage trigger settings (although for ranged weapons damage trigger setup is not done here but in RangedAttack())

**RepairCombatAgentAfterMenuClose()**
* return type void
* Called when menus (Inventory and PauseMenu) are toggled to prevent held ranged attacks from malfunctioning
* Calls UpdateAnimators() and CancelRangedAttack()

**UpdateAnimators()**
* return type void
* Called by other functions: RepairCombatAgentAfterMenuClose(), SheatheUnsheathe(), Setup()
* Manages animators' sheathed parameters and the associated input actions for main, off hand, and ranged attacks
* Manages visibility of ammunition display and sets ammunition display text

**SetAnimatorsSheathedParameterAndInputAction**
* return type void
* Called by UpdateAnimators() to set animator parameters and enable/disable input actions
* **Arguments**: bool m = main-hand sheathed state; bool o = off-hand sheathed state; r = ranged weapon sheathe state

**RangedWeaponFunction()**
* return type void
* Called by player input whenever a ranged attack is started, canceled, or completed
* **Arguments**: System.Action function = the function to call if the condition is met
* Calls the function passed to it if the ReadyToFire() boolean returns true

**ReadyToFire()**
* return type bool
* Called by RangedWeaponFunction()
* Returns true if the game is unpaused, weapon is unsheathed, and the weapon is off cooldown
* Otherwise, returns false

**ReadyRangedWeapon()**
* return type void
* Called by RangedWeaponFunction() when triggered by starting a ranged attack
* Checks to see if the player has ammunition equipped and that there is no ammunition already instantiated as a child of the ammunition container. Also checks to see if the count for the currently equipped ammunition is greater than 0 (this is intended to fix a mysterious bug that I wasn't able to reproduce: the player would be able to fire arrows infinitely, the ammo display would stay stuck at 1, when you opened the inventory the arrows would show as unequipped with a count in the negatives. I'm not sure yet if this fixes the bug but if the bug resurfaces then I guess I know this fix didn't work!)
* If so, disable the sheathe weapon action, enable the cancel weapon action, set the animator to begin drawing the ranged weapon at a speed corresponding to the weapon's draw time, and instantiate the ammunition that is preparing to be fired
* If false, the script currently throws a debug message saying that the player must equip ammunition before they can fire

**CancelRangedAttack()**
* return type void
* Called by RangedWeaponFunction() when triggered by starting a ranged attack
* If an ammunition gameobject is instantiated, return the animator's speed to normal, trigger the return to the idle animation, disable the cancel ranged attack action and enable the sheathe weapon action, and finally destroy any lingering ammunition gameobjects within the ammunition container

**RangedAttack()**
* return type void
* Called by RangedWeaponFunction() when triggered by completing/performing a ranged attack
* If an ammunition gameobject is instantiated:
1. return the animator's speed to 1, trigger the fire animation
2. disable the cancel ranged attack action and enable the sheathe weapon action
3. get a reference to the ammunition that is about to be fired and set its parent to null
4. shoot the ammunition. This process involves passing the Projectile script a list of colliders for the projectile to ignore (in this case, the player's collider) and passing in the amount of damage the ammunition should do when it hits; this is all performed in Projectile.Setup(). Next, the rigidbody of the projectile gets set to be not kinematic, and the arrow is (using transform.LookAt()) set to face wherever the camera is pointing (as opposed to the direction the ranged weapon animator has it pointing). Finally, add an impulse force to the rigidbody  using the ammunitionAppliedForce variable to determine force and the ammunition's forward vector to determine direction.
5. decrease the ammunition count by 1 using PlayerInventory.DecrementItemCount()
6. update ammunition display text
7. change the player's reticle to an x to show them that their attack is on cooldown
8. set the ranged recharged time to the appropriate value and start the cooldown management

**M_MainAttack()**
* 