Available calls

All calls are under `Hyperspace`

-----
- `:Name` indicates it is a member method and must be called with the colon, for example `Hyperspace.ships.player:GetRandomRoomCenter()`
- `.Name` indicates it is a static method or field value and must be called with the period, for example `Hyperspace.ships.enemy.shipId`
-----

- `.ships.player` (See [`ShipManager`](#shipmanager) below)
- `.ships.enemy` (See [`ShipManager`](#shipmanager) below)


## ShipManager
Extends [Targetable](#targetable) & Collidable

### Methods
- ~~`void :AddAugmentation(string augmentName)`~~ (Not yet available, suggested to do via events instead)
- ~~`void :ClearShipInfo`~~
- `int :GetAugmentationCount`
   - Returns how many augments are on the ship
- `string[] :GetAugmentationList`
   - Returns a `std::vector<std::string>` of augmentations, in Lua you can handle this as if it was an array of strings.
- `float :GetAugmentationValue(string augmentName)`
   - Returns the value of the augmentation, not exactly sure what this corresponds to.
- `bool :HasAugmentation(string augmentName)`
- `bool :HasEquipment(string equipmentName)`
- ~~`void :RemoveAugmentation(string augmentName)`~~ (Disabled, probably preferred to be done via events)
- `Pointf :GetRandomRoomCenter()`
   - Chooses a random room on the ship and returns the center point of that room
- `Pointf :GetRoomCenter(int roomId)`
   - Gets the room center point of a specific room id.
- `std::pair<int, int> :GetAvailablePower()`
   - Returns the available power, I think it's per room id so the first part of the pair is the room id and the second part is the available power in that room. There probably are easier ways to handle power information by checking the actual systems but this could be interesting for other purposes, maybe some sort of AI logic or something?
- ~~`:AddCrewMemberFromBlueprint`~~
- ~~`:AddCrewMemberFromString`~~
- ~~`:AddDrone`~~
- ~~`:AddEquipmentFromList`~~
- ~~`:AddInitialCrew`~~
- `int :AddSystem(int systemId)`
- ~~`int :AddWeapon(WeaponBlueprint weapon, int slot)`~~
- `bool :CanFitSubsystem(int systemId)`
- `bool :CanFitSystem(int systemId)`
- `int :CanUpgrade(int systemId, int amount)`
- `void :ClearStatusAll()`
- `void :ClearStatusSystem(int system)`
- ~~`CollisionResponse :CollisionMoving(Pointf start, Pointf finish, DamageParameter damage, bool raytrace)`~~ (Not yet available, CollisionResponse is not exposed yet)
- ~~`bool :CommandCrewMoveRoom(CrewMember *crew, int roomId)`~~
- `int :CountCrew(bool boarders)`
   - return count of crew on this ship, true for boarders false for regular crewmembers.
- `int :CountCrewShipId(int roomId, int shipId)`
   - Don't ask me why this is an option under `ship` but apparently you can count the crew on a different ship for some godforsaken reason rather than just using the other ship's object, we might clean this one up in the future so it's not so stupid and hide the "shipId" option.
   - For now I'd always use this as such `Hyperspace.ships.enemy:CountCrewShipId(roomId, Hyperspace.ships.enemy.shipId)` (that is I'd use the same shipId as the ship you're making the call on anyways)
- ~~`CrewDrone* :CreateCrewDrone(const DroneBlueprint *bp)`~~ Use Events
- ~~`SpaceDrone* :CreateSpaceDrone(const DroneBlueprint *bp)`~~ Use Events
- `bool :DamageArea(Pointf location, DamageParameter dmg, bool forceHit)`
   - I think this causes damage to a area like when a projectile hits but it's not tested yet, could possibly be used for bursts?
- `bool :DamageBeam(Pointf location1, Pointf location2, DamageParameter dmg)`
   - I think this cuts a beam across the ship but not sure if it renders a beam or not, could possibly be used for bursts?
- ~~`bool :DamageCrew(CrewMember *crew, DamageParameter dmg)`~~
- `int :DamageHull(int amount, bool force)`
   - It directly damages the hull? What's more to say, I think negative numbers heal the hull. Could be cool for some random lifesaving or lifetaking mechanics that run mid-battle instead of during an event. Imagine if you could dump all power into hull integrity or something and lose 10% power for the rest of the fight but gain 10% hull, could be fun!
   - No clue what the "force" damage does yet, if someone finds out please let a HS dev know to update this part of the wiki
- `void :DamageSystem(int systemId, DamageParameter damage)`
- `bool :DoSensorsProvide(int vision)`
   - Not sure what `vision` is yet, not sure if it's a room id or something (please provide info)
- `bool :DoorsFunction()`
   - Do the doors work or not
- ~~`CrewMember* :FindCrew(const CrewBlueprint *bp)`~~ Not currently available, might choose never to make available because it might be better to lookup crew by name or something rather than their full CrewBlueprint
- `bool :ForceDecreaseSystemPower(int systemId)`
- `CrewMember* :GetCrewmember(int slot, bool present)`
- `int :GetDodgeFactor()`
- `bool :GetDodged()`
   - Not sure what this represents since it's on a "ship" level instead of a projectile level or something, maybe it's timing dependent or something. If you figure it out, let us know.
- `int :GetDroneCount()`
   - Not sure if this is active drones or just all drones, I'm assuming it's all drones belonging to the ship (but not enemy drones).
- [`Drone*[]`](#drone) `:GetDroneList()`
   - Returns the list of Drones for this ship, the `std::vector` it returns can be accessed like an array in Lua
- `int :GetFireCount(int roomId)` Get number of fires in a room, could be quite useful for computing damage of multiple fires
- ~~`std::vector<CrewMember*> :GetLeavingCrew(bool intruders)`~~
- `int :GetOxygenPercentage()` Ship's overall oxygen percentage (not per-room)
- `CrewMember* :GetSelectedCrewPoint(int x, int y, bool intruder)`
- `ShieldPower :GetShieldPower()`
- [`ShipSystem*`](#shipsystem) `:GetSystem(int systemId)`
   - You can also just access the system directly with fields below if it's one of the vanilla systems like `oxygenSystem` `medbaySystem` etc... but custom systems like Temporal currently need to be accessed by id.
- [`ShipSystem*`](#shipsystem) `:GetSystemInRoom(int roomId)`
   - Returns the system in a specific room id
- `int :GetSystemPower(int systemId)`
   - How much power is assigned to this system
- `int :GetSystemPowerMax(int systemId)`
   - What is the max power level of this system, functionally this is the same as the system's "level"
- `int :GetSystemRoom(int systemId)`
   - Find what roomId a system is in, could be useful for AI targeting mechanics or some cheesy player weapon that can only attack one system or something.
- `string :GetTooltip(int x, int y)`
- `ProjectileFactory*[] :GetWeaponList()`
   - Return a vector of weapons on this ship, can be treated like an array in Lua.
- `bool :HasSystem(int systemId)`
   - Does the ship have a specific system, true/false
- `void :InstantPowerShields()`
- `bool :IsCrewFull()`
- `bool :IsCrewOverFull()`
- `int :IsSystemHacked(int systemId)`
   - I think this actually is a boolean not an int, need to double check
   - Reports if system is hacked or not pretty simple
- `void :ModifyDroneCount(int drones)`
- `void :ModifyMissileCount(int missiles)`
- `void :ModifyScrapCount(int scrap, bool income)`
   - Not sure what the "income" flag does or not
- `void :PrepareSuperBarrage()`
   - I do not know if this is safe to call
- `void :PrepareSuperDrones()`
   - I do not know if this is safe to call
- `void :RemoveItem(string name)`
   - Remove an item by name, probably from ship's inventory? Not sure though.
- `void :ResetScrapLevel()`
- `bool :RestoreCrewPositions()`
   - I believe this is the same as hitting the button to return crew to their original positions, untested.
- `CrewBlueprint :SelectRandomCrew(int seed, string racePreference)`
   - Select random crew from the ship *for ~~execution~~ selection of your diabolical plans*.
   - Not sure why there is a seed option, not sure if you should give it a fixed number or call `Hyperspace.random32()` for a nice random number.
- `void :SetDestroyed()`
   - *Blow up the damn ship Jean-Luc!*
   - Not sure if you need to also have the hull at 0 or not, but I think the hull being 0 happens to call SetDestroyed on the next game tick.
- `void :SetSystemPowerLoss(int systemId, int powerLoss)`
   - Sets a power loss level, like from an event except can be done at any time regardless of an event.
- `void :StartFire(int roomId)`
   - Yeah, it does *exactly what you think it does* [you monster](https://gfycat.com/complexcarefulant).
- `bool :SystemFunctions(int systemId)`
   - Reports if a system is working or not or broken I assume, not sure if it reports false if the system is unpowered or not
- `CrewMember*[] :TeleportCrew(int roomId, bool intruders)`
   - Teleport crew & get back the list of CrewMembers.
   - I think there might be something more you need to do to give them a destination so they don't simply get teleport-ed to space, *unless you know... that was the intention*.

### Fields
- `int` `.iShipId`
   - **Read-only**
   - The ship's ID
- [`ShipSystem*[]`](#shipsystem) `.vSystemList`
   - **Read-only** currently, however we might need to explore if this would be a safe way to remove a system
   - Fields under this object may still be mutable (see their docs).
   - Holds a vector (array in lua) of ship systems that you can iterate over
- [`OxygenSystem*`](#oxygensystem) `.oxygenSystem`
   - Field is **read-only** but fields under this object may still be mutable.
- [`TeleportSystem*`](#teleportsystem) `.teleportSystem`
   - Field is **read-only** but fields under this object may still be mutable.
- [`CloakingSystem*`](#cloakingsystem) `.cloakSystem`
   - Field is **read-only** but fields under this object may still be mutable.
- [`BatterySystem*`](#batterysystem) `.batterySystem` Backup Battery System
   - Field is **read-only** but fields under this object may still be mutable.
- [`MindSystem*`](#mindsystem) `.mindSystem` Mind Control System
   - Field is **read-only** but fields under this object may still be mutable.
- [`CloneSystem*`](#clonesystem) `.cloneSystem` Clonebay System
   - **Note:** shares system with Medbay system and both cannot exist at the same time
   - Field is **read-only** but fields under this object may still be mutable.
- [`HackingSystem*`](#hackingsystem) `.hackingSystem`
   - Field is **read-only** but fields under this object may still be mutable.
- [`Shields*`](#shieldsystem) `.shieldSystem`
   - Field is **read-only** but fields under this object may still be mutable.
- [`WeaponSystem*`](#weaponsystem) `.weaponSystem`
   - Field is **read-only** but fields under this object may still be mutable.
- [`DroneSystem*`](#dronesystem) `.droneSystem`
   - Field is **read-only** but fields under this object may still be mutable.
- [`EngineSystem*`](#enginesystem) `.engineSystem`
   - Field is **read-only** but fields under this object may still be mutable.
- [`MedbaySystem*`](#medbaysystem) `.medbaySystem`
   - **Note:** shares system with Clonebay system and both cannot exist at the same time
   - Field is **read-only** but fields under this object may still be mutable.
- [`ArtillerySystem*[]`](#artillerysystem) `.artillerySystems`
   - Array (vector) of artillery systems on this ship, you will need to check for length
   - **Note:** Unlike Lua arrays, because this is a C vector internally it will start at index `0` not index `1` so `.artillerySystems[0]` is the first artillery system.
   - Field is **read-only** but fields under this object may still be mutable.
- ~~`bool` `.showNetwork`~~
   - No clue what this does
- ~~`bool` `.addedSystem`~~
   - No clue what this does
- [`CrewMember*[]`](#crewmember) `.vCrewList`
   - Array (vector) of crew members on this ship
   - **Note:** Vectors are 0 indexed unlike lua's normal arrays
   - Field is **read-only** but fields under this object may still be mutable.
- ~~`Spreader_Fire` `.fireSpreader`~~
- ~~`Ship` `.ship`~~
- ~~`char` `.statusMessages[80]`~~
- ~~`bool` `.bGameOver`~~
- ~~`ShipManager*` `.current_target`~~ Just use `Hyperspace.ships.enemy` or `Hyperspace.ships.player` depending on the ship you're currently looking at instead.
- `std::pair<float, float>` `.jump_timer`
   - **read-only** (not sure if it's safe to make this editable)
- `int` `.fuel_count`
   - **read-only** use the modify method if you really want to change this
- ~~`bool` `.hostile_ship`~~
- ~~`bool` `.bDestroyed`~~
- `int` `.iLastDamage`
   - **read-only** (not sure if it's safe to make this editable)
- ~~`AnimationTracker` `.jumpAnimation`~~
- ~~`DamageMessage*[]` `.damMessages`~~
   - Is a vector, indexed at 0.
- ~~`int[]` `.systemKey`~~
- `int` `.currentScrap`
   - **read-only** use the modify method if you really want to change this
- `bool` `.bJumping`
   - **read-only**
- `bool` `.bAutomated`
   - **read-only**
- `int` `.shipLevel`
   - **read-only**
- `ShipBlueprint` `.myBlueprint`
   - **read-only**
- `bool` `.lastEngineStatus`
   - **read-only**
- `bool` `.lastJumpReady`
   - **read-only**
- `bool` `.bContainsPlayerCrew`
   - **read-only**
- `int` `.iIntruderCount`
   - **read-only**
- `int[][]` `.crewCounts`
   - Note: Double vector, both indices start at 0
   - Field is **read-only** but fields under this object may still be mutable.
- `int` `.tempDroneCount`
   - **read-only**
- `int` `.tempMissileCount`
   - **read-only**
- ~~`Animation[]` `.explosions`~~
- `bool[]` `.tempVision`
   - **read-only**
   - Note: Vectors start at index 0, unlike normal arrays in Lua
- `bool` `.bHighlightCrew`
- ~~[`Drone*[]`](#drone) `.droneTrash`~~
- ~~`SpaceDrone*[]` `.spaceDrones`~~
- ~~`SpaceDrone*[]` `.newDroneArrivals`~~
- ~~`int` `.bpCount`~~
- ~~`int` `.iCustomizeMode`~~
- `bool` `.bShowRoom`
- `Projectile*[]` `.superBarrage`
   - Note: Vectors start at index 0, unlike normal arrays in Lua
- `bool` `.bInvincible`
- `SpaceDrone*[]` `.superDrones`
   - Note: Vectors start at index 0, unlike normal arrays in Lua
- ~~`GL_Primitive*` `.highlight`~~
- `int` `.failedDodgeCounter`
- ~~`float[]` `.hitByBeam`~~
- `bool` `.enemyDamagedUncloaked`
- `int` `.damageCloaked`
- ~~`std::map<int, int>` `.killedByBeam`~~
- ~~`int` `.minBeaconHealth`~~
- ~~`ParticleEmitter*[]` `.fireExtinguishers`~~
- ~~`bool` `.bWasSafe`~~

## Targetable
***Not yet exposed***

### Methods
- ~~`Pointf :GetWorldCenterPoint()`~~
- ~~`Pointf :GetRandomTargettingPoint(bool unk)`~~
- ~~`std::vector<Pointf> :GetAllTargettingPoints()`~~
- ~~`Globals::Ellipse :GetShieldShape()`~~
- ~~`ShieldPower :GetShieldPower()`~~
- ~~`int :GetSpaceId()`~~
- ~~`Pointf :GetSpeed()`~~
- ~~`int :GetOwnerId()`~~
- ~~`int :GetSelfId()`~~
- ~~`bool :IsCloaked()`~~
- ~~`void :DamageTarget(Pointf pos, DamageParameter damage)`~~
- ~~`bool :GetIsDying()`~~
- ~~`bool :GetIsJumping()`~~
- ~~`bool :ValidTarget()`~~
- ~~`Globals::Rect :GetShape()`~~

### Fields
- ~~`int` `.type`~~
- ~~`bool` `.hostile`~~
- ~~`bool` `.targeted`~~

## ShipSystem

### Static methods
These are called either under `Hyperspace.ShipSystem` or an existing object (for example you could call `Hyperspace.ShipSystem.GetLevelDescription(` or `Hyperspace.ships.player.oxygenSystem.GetLevelDescription(` with the same effect (although constructors probably don't make any sense to call in the second manner)
- `Hyperspace.ShipSystem.ShipSystem()` Default Constructor
- ~~`Hyperspace.ShipSystem.ShipSystem(int systemId, int roomId, int shipId, int startingPower)` Constructor~~
- `string .GetLevelDescription(int systemId, int level, bool tooltip)`
- `bool .IsSubsystem(int systemType)`
- `int .NameToSystemId(string name)`
- `string .SystemIdToName(int systemId)`

### Methods
- `void :SetSelected(int selectedState)`
- `int :GetSelected()`
- `bool :CompletelyDestroyed()`
- `string* :GetName()`
- `void :SetName(string name)`
- `void :Repair()`
   - Not sure if this is a function called every tick to cause repairs or what, probably not useful to lua
- `bool :PartialRepair(float speed, bool autoRepair)`
   - Cause a partial repair of a system (opposite of partialDamage) must be called every tick or else you will not see any change
- `bool :PartialDamage(float amount)`
   - Must be called every tick or else you will not see any change
- `bool :NeedsRepairing()`
- `bool :Functioning()`
- `bool :CanBeSabotaged()`
- `float :GetDamage()`
- ~~`Location* :GetLocation()`~~
- ~~`Location* :GetGridLocation()`~~
- `void :SetDamage(float damage)`
- `void :SetMaxDamage(float maxDamage)`
- `void :SetLocation(Point position)`
- `int :GetId()`
- `bool :IsRoomBased()`
- `int :GetRoomId()`
- `bool :Ioned()`
- `void :SetRoomId()`
- `void :SetHackingLevel(int level)`
- `void :ForceBatteryPower(int power)`
- `void :RemoveBatteryPower()`
- ~~`WeaponBlueprint* :GetWeaponInfo()`~~
- ~~`string* :GetOverrideTooltip()`~~
- `void :CheckMaxPower()`
- `void :SetBonusPower(int amount, int permanentPower)`
- `void :AddDamage(int amount)`
- `bool :ForceDecreasePower(int powerLoss)`
- `bool :ForceIncreasePower(int power)`
- `void :StopHacking()`
- `bool :GetNeedsPower()`
- `bool :Clickable()`
- `bool :Powered()`
- ~~`void :ShipDestroyed()`~~
- `void :AddLock(int lock)`
- `void :ClearStatus()`
- `bool :DamageOverTime(float damageIncrement)`
- `bool :DecreasePower(bool force)`
- `int :GetEffectivePower()`
- `bool :GetLocked()`
- `int :GetMaxPower()`
- `int :GetPowerCap()`
- `bool :IncreasePower(int amount, bool force)`
- ~~`bool :Ioned(int num)`~~
- `int :IsMannedBoost()`
- `void :LockSystem(int lock)`
- `void SetPowerCap(int cap)`
- `int SetPowerLoss(int power)`
- `bool UpgradeSystem(int amount)`
   - Upgrading a system is basically the same as changing the max power of a system although I think max power might reset after a jump? Not sure haven't tested.
   - I think negative upgrades (downgrades) are allowed, please report if they are not.

### Fields

- ~~`int` `.selectedState`~~
- ~~`ShipObject` `._shipObj`~~
- `float` `.fDamage`
- `Point` `.pLoc`
- `float` `.fMaxDamage`
- `string` `.name`
- `int` `.roomId`
- `int` `.iRepairCount`
- `int` `.iSystemType`
- `bool` `.bNeedsManned`
- `bool` `.bManned`
- `int` `.iActiveManned`
- `bool` `.bBoostable`
- `std::pair<int, int>` `.powerState`
- `int` `.iRequiredPower`
- ~~`GL_Texture*` `.imageIcon`~~
- ~~`GL_Primitive*` `.iconPrimitive`~~
- ~~`GL_Primitive*` `.iconBorderPrimitive`~~
- ~~`GL_Primitive*` `.iconPrimitives[20]`~~
- ~~`CachedRect` `.partialDamageRect`~~
- ~~`CachedRectOutline` `.lockOutline`~~
- ~~`Globals::Rect` `.roomShape`~~
- `bool` `.bOnFire`
- `bool` `.bBreached`
- `std::pair<int, int>` `.healthState`
- `float` `.fDamageOverTime`
- `float` `.fRepairOverTime`
- `bool` `.damagedLastFrame`
   - I don't know if this can be set to true per-frame to hold the damage over time progression counter, it might be able to freeze the graphic so it doesn't count down.
- `bool` `.repairedLastFrame`
   - I don't know if this can be set to true per-frame to hold the repair over time progression counter, it might be able to freeze the graphic so it doesn't count down.
- `int` `.originalPower`
- `bool` `.bNeedsPower`
- `int` `.iTempPowerCap`
- `int` `.iTempPowerLoss`
- `int` `.iTempDividePower`
- `int` `.iLockCount`
- [`TimerHelper`](#timerhelper) `.lockTimer`
- `bool` `.bExploded`
- `bool` `.bOccupied`
- `bool` `.bFriendlies`
- `string` `.interiorImageName`
- `GL_Primitive*` `.interiorImage`
- `GL_Primitive*` `.interiorImageOn`
- `GL_Primitive*` `.interiorImageManned`
- `GL_Primitive*` `.interiorImageMannedFancy`
- `int` `.lastUserPower`
- `int` `.iBonusPower`
- `int` `.iLastBonusPower`
- `Pointf` `.location`
- `int` `.bpCost`
- [`AnimationTracker`](#animationtracker) `.flashTracker`
- `int` `.maxLevel`
- `int` `.iBatteryPower`
- `int` `.iHackEffect`
- `bool` `.bUnderAttack`
- `bool` `.bLevelBoostable`
- `bool` `.bTriggerIon`
- ~~`std::vector<Animation>` `.damagingEffects`~~
- `int` `.computerLevel`

## ArtillerySystem
**Extends [`ShipSystem`](#shipsystem)**

### Fields
- [`ProjectileFactory*`](#projectilefactory) `.projectileFactory`
- [`Targetable*`](#targetable) `.target`
- `bool` `.bCloaked`

## EngineSystem
**Extends [`ShipSystem`](#shipsystem)**
No additional items over base `ShipSystem`

## MedbaySystem
**Extends [`ShipSystem`](#shipsystem)**
No additional items over base `ShipSystem`

## DroneSystem
**Extends [`ShipSystem`](#shipsystem)**

### Methods
- `bool` `:DePowerDrone(Drone* drone, bool unknown)`
- `void` `:RemoveDrone(int slot)`
- `void` `:SetBonusPower(int amount, int permanentPower)`

### Fields
- [`Drone*[]`](#drone) `.drones`
   - Vector starts at index 0 not 1.
- `int` `.drone_count`
- `int` `.drone_start`
- [`Targetable*`](#targetable) `.targetShip`
- `bool[]` `.userPowered`
   - Vector starts at index 0 not 1.
- `int` `.slot_count`
- `int` `.iStartingBatteryPower`
- `bool[]` `.repowerList`
   - Vector starts at index 0 not 1.