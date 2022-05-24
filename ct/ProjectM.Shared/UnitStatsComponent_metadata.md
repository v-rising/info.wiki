Type: ProjectM.UnitStatsComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: UnitBaseStatsType
		Type: ProjectM.UnitBaseStatsType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UnitStatsAssetPhysicalSettings
		Type: ProjectM.Unit_StatsSettings_Asset
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OverridePhysicalPower
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UnitStatsAssetSpellSettings
		Type: ProjectM.Unit_StatsSettings_Asset
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OverrideSpellPower
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: UnitStatsAssetResourceSettings
		Type: ProjectM.Unit_StatsSettings_Asset
		Offset in Defining Type: 0x40
		Has Default: False

	Field: OverrideResourcePower
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: UnitStatsAssetSiegeSettings
		Type: ProjectM.Unit_StatsSettings_Asset
		Offset in Defining Type: 0x50
		Has Default: False

	Field: OverrideSiegePower
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ResourceYieldModifier
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: ReducedResourceDurabilityLoss
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: PhysicalResistance
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: SpellResistance
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: FireResistance
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: HolyResistance
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Field: SilverResistance
		Type: System.Int32
		Offset in Defining Type: 0x74
		Has Default: False

	Field: GarlicResistance
		Type: System.Int32
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SunResistance
		Type: System.Int32
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: PassiveHealthRegen
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: PhysicalCriticalStrikeChance
		Type: System.Single
		Offset in Defining Type: 0x84
		Has Default: False

	Field: PhysicalCriticalStrikeDamage
		Type: System.Single
		Offset in Defining Type: 0x88
		Has Default: False

	Field: SpellCriticalStrikeChance
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: SpellCriticalStrikeDamage
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: AttackSpeed
		Type: System.Single
		Offset in Defining Type: 0x94
		Has Default: False

	Field: PrimaryAttackSpeed
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: DamageVsUndeads
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: DamageVsHumans
		Type: System.Single
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: DamageVsDemons
		Type: System.Single
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: DamageVsMechanical
		Type: System.Single
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: DamageVsBeasts
		Type: System.Single
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: DamageVsCastleObjects
		Type: System.Single
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: DamageVsPlayerVampires
		Type: System.Single
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: DamageVsWood
		Type: System.Single
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: DamageVsMineral
		Type: System.Single
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: DamageVsVegetation
		Type: System.Single
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: DamageVsLightArmor
		Type: System.Single
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: DamageVsHeavyArmor
		Type: System.Single
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: DamageVsMagic
		Type: System.Single
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: ResistVsUndeads
		Type: System.Single
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: ResistVsHumans
		Type: System.Single
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: ResistVsDemons
		Type: System.Single
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: ResistVsMechanical
		Type: System.Single
		Offset in Defining Type: 0xDC
		Has Default: False

	Field: ResistVsBeasts
		Type: System.Single
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: ResistVsPlayerVampires
		Type: System.Single
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: HealthRecovery
		Type: System.Single
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027DED70
		Ram Offset 0x1827dff70
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: FetchStatValueFromAsset:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x027DF7D0
		Ram Offset 0x1827e09d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unitLevel
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: statValue
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: baseValue
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: statsAsset
			Type: ProjectM.Unit_StatsSettings_Asset
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027DFA30
		Ram Offset 0x1827e0c30
		Virtual Method Slot: 65535
