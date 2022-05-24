Type: ProjectM.ServerGameBalanceSettings:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Nested Types:
		ProjectM.ServerGameBalanceSettings/SerializeType

	Static Field: API_Version
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Field: Version
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: UnlockedResearch
		Type: Unity.Collections.FixedListInt64
		Offset in Defining Type: 0x4
		Has Default: False

	Field: OverrideVBloodUnitSettings
		Type: Unity.Collections.FixedList512`1<ProjectM.VBloodUnitSetting/StructData>
		Offset in Defining Type: 0x44
		Has Default: False

	Field: UnlockedAchievements
		Type: Unity.Collections.FixedListInt512
		Offset in Defining Type: 0x244
		Has Default: False

	Field: CastleStatModifiers_Global
		Type: ProjectM.CastleStatModifiers
		Offset in Defining Type: 0x444
		Has Default: False

	Field: StarterEquipmentId
		Type: System.Int32
		Offset in Defining Type: 0x54C
		Has Default: False

	Field: StarterResourcesId
		Type: System.Int32
		Offset in Defining Type: 0x550
		Has Default: False

	Field: GameTime
		Type: ProjectM.GameTimeModifiers/StructData
		Offset in Defining Type: 0x554
		Has Default: False

	Field: UnitModifiers_Global
		Type: ProjectM.UnitStatModifiers/StructData
		Offset in Defining Type: 0x55E
		Has Default: False

	Field: UnitModifiers_VBlood
		Type: ProjectM.UnitStatModifiers/StructData
		Offset in Defining Type: 0x562
		Has Default: False

	Field: VampireModifiers
		Type: ProjectM.VampireStatModifiers/StructData
		Offset in Defining Type: 0x566
		Has Default: False

	Field: EquipmentModifiers_Global
		Type: ProjectM.EquipmentStatModifiers/StructData
		Offset in Defining Type: 0x576
		Has Default: False

	Field: JournalVBloodSourceUnitMaxDistance
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x584
		Has Default: False

	Field: PvPVampireRespawnModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x586
		Has Default: False

	Field: InventoryStacksModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x588
		Has Default: False

	Field: DropTableModifier_General
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x58A
		Has Default: False

	Field: DropTableModifier_Missions
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x58C
		Has Default: False

	Field: MaterialYieldModifier_Global
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x58E
		Has Default: False

	Field: BloodEssenceYieldModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x590
		Has Default: False

	Field: BloodDrainModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x592
		Has Default: False

	Field: DurabilityDrainModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x594
		Has Default: False

	Field: GarlicAreaStrengthModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x596
		Has Default: False

	Field: HolyAreaStrengthModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x598
		Has Default: False

	Field: SilverStrengthModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x59A
		Has Default: False

	Field: SunDamageModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x59C
		Has Default: False

	Field: CastleBloodEssenceDrainModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x59E
		Has Default: False

	Field: CastleDecayRateModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5A0
		Has Default: False

	Field: CastleSiegeTimer
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5A2
		Has Default: False

	Field: CastleUnderAttackTimer
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5A4
		Has Default: False

	Field: BuildCostModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5A6
		Has Default: False

	Field: RecipeCostModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5A8
		Has Default: False

	Field: CraftRateModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5AA
		Has Default: False

	Field: ResearchCostModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5AC
		Has Default: False

	Field: RefinementCostModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5AE
		Has Default: False

	Field: RefinementRateModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5B0
		Has Default: False

	Field: ResearchTimeModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5B2
		Has Default: False

	Field: DismantleResourceModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5B4
		Has Default: False

	Field: Death_DurabilityFactorLoss
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5B6
		Has Default: False

	Field: Death_DurabilityLossFactorAsResources
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5B8
		Has Default: False

	Field: ServantConvertRateModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5BA
		Has Default: False

	Field: RepairCostModifier
		Type: Unity.Mathematics.half
		Offset in Defining Type: 0x5BC
		Has Default: False

	Field: PvPProtectionMode
		Type: ProjectM.PvPProtectionMode
		Offset in Defining Type: 0x5BE
		Has Default: False

	Field: GameModeType
		Type: ProjectM.GameModeType
		Offset in Defining Type: 0x5BF
		Has Default: False

	Field: CastleDamageMode
		Type: ProjectM.CastleDamageMode
		Offset in Defining Type: 0x5C0
		Has Default: False

	Field: PlayerDamageMode
		Type: ProjectM.PlayerDamageMode
		Offset in Defining Type: 0x5C1
		Has Default: False

	Field: CastleHeartDamageMode
		Type: ProjectM.CastleHeartDamageMode
		Offset in Defining Type: 0x5C2
		Has Default: False

	Field: SiegeWeaponHealth
		Type: ProjectM.SiegeWeaponHealth
		Offset in Defining Type: 0x5C3
		Has Default: False

	Field: DeathContainerPermission
		Type: ProjectM.DeathContainerPermission
		Offset in Defining Type: 0x5C4
		Has Default: False

	Field: RelicSpawnType
		Type: ProjectM.RelicSpawnType
		Offset in Defining Type: 0x5C5
		Has Default: False

	Field: PlayerInteractionSettings
		Type: ProjectM.PlayerInteractionSettings/StructData
		Offset in Defining Type: 0x5C8
		Has Default: False

	Field: CastleMinimumDistanceInFloors
		Type: System.Byte
		Offset in Defining Type: 0x5DC
		Has Default: False

	Field: ClanSize
		Type: System.Byte
		Offset in Defining Type: 0x5DD
		Has Default: False

	Field: AllWaypointsUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0x5DE
		Has Default: False

	Field: AllowGlobalChat
		Type: System.Boolean
		Offset in Defining Type: 0x5DF
		Has Default: False

	Field: BloodBoundEquipment
		Type: System.Boolean
		Offset in Defining Type: 0x5E0
		Has Default: False

	Field: FreeCastleDestroy
		Type: System.Boolean
		Offset in Defining Type: 0x5E1
		Has Default: False

	Field: FreeCastleClaim
		Type: System.Boolean
		Offset in Defining Type: 0x5E2
		Has Default: False

	Field: AnnounceSiegeWeaponSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x5E3
		Has Default: False

	Field: ShowSiegeWeaponMapIcon
		Type: System.Boolean
		Offset in Defining Type: 0x5E4
		Has Default: False

	Field: TeleportBoundItems
		Type: System.Boolean
		Offset in Defining Type: 0x5E5
		Has Default: False

	Field: CanLootEnemyContainers
		Type: System.Boolean
		Offset in Defining Type: 0x5E6
		Has Default: False

	Method: SerializeBase:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EE2F20
		Ram Offset 0x182ee4120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: SerializeAdditional:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EE2BB0
		Ram Offset 0x182ee3db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE35C0
		Ram Offset 0x182ee47c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 2:
			Name: serializeType
			Type: ProjectM.ServerGameBalanceSettings/SerializeType
			Default Value: 
	Method: DeserializeBase:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE2360
		Ram Offset 0x182ee3560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: DeserializeAdditional:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE21F0
		Ram Offset 0x182ee33f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: output
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.ServerGameBalanceSettings
		File Offset 0x02EE28A0
		Ram Offset 0x182ee3aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: serializeType
			Type: ProjectM.ServerGameBalanceSettings/SerializeType
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02EE3950
		Ram Offset 0x182ee4b50
		Virtual Method Slot: 3

	Method: Get:
		Accessibility: Public
		Return Type: ProjectM.ServerGameBalanceSettings
		File Offset 0x02EE2A90
		Ram Offset 0x182ee3c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverGameBalanceSettings
			Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
			Default Value: 
	Method: IsHardCore:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE2B60
		Ram Offset 0x182ee3d60
		Virtual Method Slot: 65535

	Method: IsVampirePvPEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE2B80
		Ram Offset 0x182ee3d80
		Virtual Method Slot: 65535

	Method: IsCastlePvPEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE2B30
		Ram Offset 0x182ee3d30
		Virtual Method Slot: 65535
