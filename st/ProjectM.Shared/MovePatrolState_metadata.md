Type: ProjectM.MovePatrolState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: FromPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ToPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xC
		Has Default: False

	Field: TargetPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x18
		Has Default: False

	Field: WaypointProgress
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Type
		Type: ProjectM.PatrolType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Speed
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: RotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SmoothPointDistance
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: WaitTime
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: WaitDuration
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: WaitRotation
		Type: System.Nullable`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Status
		Type: ProjectM.PatrolStatus
		Offset in Defining Type: 0x54
		Has Default: False

	Field: Flip
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False
