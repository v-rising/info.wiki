Type: ProjectM.RandomizedSpawnChain:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Settings
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SpawnChainInstance
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: LastChildSurplusAutoChainTime
		Type: System.Double
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False
