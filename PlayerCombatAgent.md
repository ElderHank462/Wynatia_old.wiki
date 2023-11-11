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
* Called once, on the first frame the script is awake
* Sets the playerInput, playerEquipment, and reticleController variables.
* Sets up combat input callbacks
* Assigns weapon container's respective animators with GetComponent

**Setup()**
* Called once, after PlayerEquipment has performed LoadEquipment()
* Recalls the sheathe state of the player's weapons from ES3
* Calls UpdateCombatAgentVariables() and UpdateAnimators()

**OnApplicationQuit()**
* Called once, when the player has quit the standalone or exited playmode in the editor
* Saves the player's weapon(s) sheathe state in ES3

**SheatheUnsheathe()**
* Called via player input, when player presses "Sheathe Weapon" key
* Inverts the weaponSheathed parameter
* Calls UpdateCombatAgentVariables() and UpdateAnimators()

**UpdateCombatAgentVariables()**
* Called by other functions: Setup(), SheatheUnsheathe(), M_MainAttack(), M_OffAttack(), M_MainPowerAttack(), M_OffPowerAttack(), PlayerEquipment.OffToMainHand(), PlayerEquipment.InstantiateWeapon(), PlayerInventory.OnInventory()
* Assigns mainHandDamageTrigger and offHandDamageTrigger using GetComponentInChildren<>() (which returns null if no DamageTrigger is found)
* Sets damage variables, cooldown variables, draw time (for ranged weapons), and damage trigger settings (although for ranged weapons damage trigger setup is not done here but in RangedAttack())

**RepairCombatAgentAfterMenuClose()**
* Called