Type: ProjectM.UnitSpawnerstation:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: MaxSpawnedUnits
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SpawnRadiusMin
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SpawnRadiusMax
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OnDestroyAction
		Type: ProjectM.UnitSpawnerOnDestroyAction
		Offset in Defining Type: 0xC
		Has Default: False

	Field: CurrentRecipeGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Progress
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: IsWorking
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ActiveSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ActiveSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x20
		Has Default: False

	Field: InactiveSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x28
		Has Default: False

	Field: InactiveSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x2C
		Has Default: False
