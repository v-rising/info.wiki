Type: ProjectM.SpawnMinionOnGameplayEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: EventIdIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EventIdCount
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ConditionIndex
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: MinionPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Location
		Type: ProjectM.SpawnMiniononGameplayEventLocation
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Rotation
		Type: ProjectM.SpawnMinionOnGameplayEventRotation
		Offset in Defining Type: 0x14
		Has Default: False

	Field: MinDistance
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Count
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: EventTargetAggroBoost
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: IncludeInMinionCount
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CanBeConsumed
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Field: TriggerMasterDeathActionOnDowned
		Type: System.Boolean
		Offset in Defining Type: 0x2A
		Has Default: False

	Field: MasterDeathAction
		Type: ProjectM.MinionMasterDeathAction
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: MasterDeathBuffPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SpawnBuffsEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x34
		Has Default: False

	Field: SpawnSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: StatsOverrides
		Type: ProjectM.SpawnMinionOnGameplayEventStatsOverrides
		Offset in Defining Type: 0x40
		Has Default: False
