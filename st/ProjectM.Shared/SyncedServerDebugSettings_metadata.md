Type: ProjectM.SyncedServerDebugSettings:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: SunDamageDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: DurabilityDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x1
		Has Default: False

	Field: BloodDrainDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x2
		Has Default: False

	Field: CooldownsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x3
		Has Default: False

	Field: BuildCostsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: TutorialPopupsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x5
		Has Default: False

	Field: AllProgressionUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0x6
		Has Default: False

	Field: PlayersInvulnerabilityEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x7
		Has Default: False

	Field: DayNightCycleDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: NPCsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x9
		Has Default: False

	Field: BuildingAreaRestrictionDisabled
		Type: System.Boolean
		Offset in Defining Type: 0xA
		Has Default: False

	Field: BuildingPlacementRestrictionsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0xB
		Has Default: False

	Field: FreeBuildingPlacementEnabled
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: BuildingReplacementDisabled
		Type: System.Boolean
		Offset in Defining Type: 0xD
		Has Default: False

	Field: BuildingFloorTerritoryDisabled
		Type: System.Boolean
		Offset in Defining Type: 0xE
		Has Default: False

	Field: BuildingEnableDebugging
		Type: System.Boolean
		Offset in Defining Type: 0xF
		Has Default: False

	Field: AllWaypointsUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: AggroDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x11
		Has Default: False

	Field: DropsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x12
		Has Default: False

	Field: Use3DHeight
		Type: System.Boolean
		Offset in Defining Type: 0x13
		Has Default: False

	Field: TileCollisionDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False

	Field: DynamicCollisionDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x15
		Has Default: False

	Field: DynamicCloudsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x16
		Has Default: False

	Field: HitEffectsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x17
		Has Default: False

	Field: HighCastleRoofsEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LinnCastleRoofsEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: FeedWoundedRequirementDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: UseSunblockerChecksForFly
		Type: System.Boolean
		Offset in Defining Type: 0x1B
		Has Default: False

	Field: CastleLimitsDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: UseDeathSequencesInsteadOfRagdolls
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: DisableDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x1E
		Has Default: False

	Field: AdminOnlyDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x1F
		Has Default: False

	Field: EveryoneIsAdmin
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CastleHeartBloodEssenceDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x22
		Has Default: False

	Method: GetSettingsFromDisk:
		Accessibility: Private
		Return Type: ProjectM.ServerDebugSettings
		File Offset 0x01C74FC0
		Ram Offset 0x181c75bc0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C75620
		Ram Offset 0x181c76220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: disableDebugEvents
			Type: System.Boolean
			Default Value: False
		Parameter 1:
			Name: adminOnlyDebugEvents
			Type: System.Boolean
			Default Value: False
		Parameter 2:
			Name: everyoneIsAdmin
			Type: System.Boolean
			Default Value: False
	Method: TryGetServerDebugSettings:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01C75E50
		Ram Offset 0x181c76a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ServerDebugSettings
			Default Value: 
	Method: TryGetServerDebugSettings:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01C75EB0
		Ram Offset 0x181c76ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: settings
			Type: ProjectM.ServerDebugSettings
			Default Value: 
	Method: ApplyFromSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C74EE0
		Ram Offset 0x181c75ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ServerDebugSettings
			Default Value: 
	Method: SetSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C75AE0
		Ram Offset 0x181c766e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.DebugSettingType
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: SaveToSettingsFile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C756B0
		Ram Offset 0x181c762b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.DebugSettingType
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: ProjectM.SyncedServerDebugSettings
		File Offset 0x01C75480
		Ram Offset 0x181c76080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: ProjectM.SyncedServerDebugSettings
		File Offset 0x01C751F0
		Ram Offset 0x181c75df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: GetSmart:
		Accessibility: Public
		Return Type: ProjectM.SyncedServerDebugSettings
		File Offset 0x01C75050
		Ram Offset 0x181c75c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverDebugSettings
			Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
			Default Value: 