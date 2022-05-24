Type: ProjectM.HitTrigger:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OriginPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x8
		Has Default: False

	Field: CollisionPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x14
		Has Default: False

	Field: CollisionRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Handled
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Ignore
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Field: HitGroup
		Type: ProjectM.HitGroup
		Offset in Defining Type: 0x34
		Has Default: False

	Field: CastIndex
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False
