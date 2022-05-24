Type: ProjectM.ServerGameSettings:
	Base Class: 
		ProjectM.Shared.SettingsBase

	Interfaces:
		System.ICloneable

	Static Field: DefaultPath
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: LocalPath
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: GameModeType
		Type: ProjectM.GameModeType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CastleDamageMode
		Type: ProjectM.CastleDamageMode
		Offset in Defining Type: 0x21
		Has Default: False

	Field: SiegeWeaponHealth
		Type: ProjectM.SiegeWeaponHealth
		Offset in Defining Type: 0x22
		Has Default: False

	Field: PlayerDamageMode
		Type: ProjectM.PlayerDamageMode
		Offset in Defining Type: 0x23
		Has Default: False

	Field: CastleHeartDamageMode
		Type: ProjectM.CastleHeartDamageMode
		Offset in Defining Type: 0x24
		Has Default: False

	Field: PvPProtectionMode
		Type: ProjectM.PvPProtectionMode
		Offset in Defining Type: 0x25
		Has Default: False

	Field: DeathContainerPermission
		Type: ProjectM.DeathContainerPermission
		Offset in Defining Type: 0x26
		Has Default: False

	Field: RelicSpawnType
		Type: ProjectM.RelicSpawnType
		Offset in Defining Type: 0x27
		Has Default: False

	Field: CanLootEnemyContainers
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BloodBoundEquipment
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Field: TeleportBoundItems
		Type: System.Boolean
		Offset in Defining Type: 0x2A
		Has Default: False

	Field: AllowGlobalChat
		Type: System.Boolean
		Offset in Defining Type: 0x2B
		Has Default: False

	Field: AllWaypointsUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: FreeCastleClaim
		Type: System.Boolean
		Offset in Defining Type: 0x2D
		Has Default: False

	Field: FreeCastleDestroy
		Type: System.Boolean
		Offset in Defining Type: 0x2E
		Has Default: False

	Field: InactivityKillEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x2F
		Has Default: False

	Field: InactivityKillTimeMin
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: InactivityKillTimeMax
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: InactivityKillSafeTimeAddition
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: InactivityKillTimerMaxItemLevel
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: DisableDisconnectedDeadEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DisableDisconnectedDeadTimer
		Type: System.Int32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: InventoryStacksModifier
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: DropTableModifier_General
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: DropTableModifier_Missions
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: MaterialYieldModifier_Global
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: BloodEssenceYieldModifier
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: JournalVBloodSourceUnitMaxDistance
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: PvPVampireRespawnModifier
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: CastleMinimumDistanceInFloors
		Type: System.Byte
		Offset in Defining Type: 0x64
		Has Default: False

	Field: ClanSize
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: BloodDrainModifier
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: DurabilityDrainModifier
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Field: GarlicAreaStrengthModifier
		Type: System.Single
		Offset in Defining Type: 0x74
		Has Default: False

	Field: HolyAreaStrengthModifier
		Type: System.Single
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SilverStrengthModifier
		Type: System.Single
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: SunDamageModifier
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: CastleDecayRateModifier
		Type: System.Single
		Offset in Defining Type: 0x84
		Has Default: False

	Field: CastleBloodEssenceDrainModifier
		Type: System.Single
		Offset in Defining Type: 0x88
		Has Default: False

	Field: CastleSiegeTimer
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: CastleUnderAttackTimer
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: AnnounceSiegeWeaponSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x94
		Has Default: False

	Field: ShowSiegeWeaponMapIcon
		Type: System.Boolean
		Offset in Defining Type: 0x95
		Has Default: False

	Field: BuildCostModifier
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: RecipeCostModifier
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: CraftRateModifier
		Type: System.Single
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ResearchCostModifier
		Type: System.Single
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: RefinementCostModifier
		Type: System.Single
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: RefinementRateModifier
		Type: System.Single
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: ResearchTimeModifier
		Type: System.Single
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: DismantleResourceModifier
		Type: System.Single
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: ServantConvertRateModifier
		Type: System.Single
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: RepairCostModifier
		Type: System.Single
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: Death_DurabilityFactorLoss
		Type: System.Single
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: Death_DurabilityLossFactorAsResources
		Type: System.Single
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: StarterEquipmentId
		Type: System.Int32
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: StarterResourcesId
		Type: System.Int32
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: VBloodUnitSettings
		Type: System.Collections.Generic.List`1<ProjectM.VBloodUnitSetting>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: UnlockedAchievements
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: UnlockedResearchs
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: GameTimeModifiers
		Type: ProjectM.GameTimeModifiers
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: VampireStatModifiers
		Type: ProjectM.VampireStatModifiers
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: UnitStatModifiers_Global
		Type: ProjectM.UnitStatModifiers
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: UnitStatModifiers_VBlood
		Type: ProjectM.UnitStatModifiers
		Offset in Defining Type: 0x100
		Has Default: False

	Field: EquipmentStatModifiers_Global
		Type: ProjectM.EquipmentStatModifiers
		Offset in Defining Type: 0x108
		Has Default: False

	Field: CastleStatModifiers_Global
		Type: ProjectM.CastleStatModifiersEditor
		Offset in Defining Type: 0x110
		Has Default: False

	Field: PlayerInteractionSettings
		Type: ProjectM.PlayerInteractionSettings
		Offset in Defining Type: 0x118
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01542CA0
		Ram Offset 0x1815438a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015436C0
		Ram Offset 0x1815442c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadDefault
			Type: System.Boolean
			Default Value: 
	Method: get_Verbose:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 4

	Method: ToTemplateHash:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01542AD0
		Ram Offset 0x1815436d0
		Virtual Method Slot: 65535

	Method: ToTemplateHash:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01542A10
		Ram Offset 0x181543610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: json
			Type: System.String
			Default Value: 
	Method: Clone:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x01540C00
		Ram Offset 0x181541800
		Virtual Method Slot: 5

	Method: ToStruct:
		Accessibility: Public
		Return Type: ProjectM.ServerGameBalanceSettings
		File Offset 0x01541330
		Ram Offset 0x181541f30
		Virtual Method Slot: 65535

	Method: IsHardCore:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01541310
		Ram Offset 0x181541f10
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01542B90
		Ram Offset 0x181543790
		Virtual Method Slot: 65535
