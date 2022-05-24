Type: ProjectM.RespawnPoint:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SpawnExitOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SpawnDelayBuff
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SpawnSleepingBuff
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: RespawnPointType
		Type: ProjectM.RespawnPointType
		Offset in Defining Type: 0x14
		Has Default: False

	Field: RespawnPointOwner
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x18
		Has Default: False
