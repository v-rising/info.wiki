Type: ProjectM.PlayImpactOnGameplayEvent:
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

	Field: PrimarySequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ImpactMappingGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SkipMaterialSequence
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: RotationOffsetEulerMin
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x14
		Has Default: False

	Field: RotationOffsetEulerMax
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Scale
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ConditionIndex
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SequenceRotationTarget
		Type: ProjectM.PlaySequenceOnGameplayEventTarget
		Offset in Defining Type: 0x34
		Has Default: False
