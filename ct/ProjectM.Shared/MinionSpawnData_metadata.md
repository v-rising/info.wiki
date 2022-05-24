Type: ProjectM.MinionSpawnData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: HealthUnitBaseStatsType
		Type: ProjectM.UnitBaseStatsType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: UnitStatsUnitBaseStatsType
		Type: ProjectM.UnitBaseStatsType
		Offset in Defining Type: 0x1
		Has Default: False

	Field: HealthSettingsPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SpellPowerSettingsPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: PhysicalPowerSettingsPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: MaxHealthFactor
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: OverrideMaxHealth
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: OverridePhysicalPower
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OverrideSpellPower
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False
