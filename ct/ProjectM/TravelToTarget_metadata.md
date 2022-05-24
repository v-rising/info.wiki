Type: ProjectM.TravelToTarget:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x0
		Has Default: False

	Field: StartPosition
		Type: System.Nullable`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: StartRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x18
		Has Default: False

	Field: EndPositionTarget
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TargetRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Target
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x44
		Has Default: False

	Field: OffsetType
		Type: ProjectM.TravelToTargetOffsetType
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Offset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x54
		Has Default: False

	Field: TargetStartPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x60
		Has Default: False

	Field: YOffset
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: TravelSpeedBasedOnDistance
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Field: BuffLifetime
		Type: System.Single
		Offset in Defining Type: 0x74
		Has Default: False

	Field: FetchLocationFirstFrame
		Type: System.Boolean
		Offset in Defining Type: 0x78
		Has Default: False

	Field: UseVisualOffset
		Type: System.Boolean
		Offset in Defining Type: 0x79
		Has Default: False
