Type: ProjectM.ServantCoffinEffects:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SpawnExitOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SpawnTravelBuff
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SpawnAnimationGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ActiveConversionGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ActiveConversionState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ActiveServantGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ActiveServantState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x24
		Has Default: False

	Field: WakeUpReadyGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: WakeUpReadyState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x30
		Has Default: False
