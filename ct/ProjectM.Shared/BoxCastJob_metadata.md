Type: ProjectM.Scripting.BoxCastJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Jobs.IJob

	Field: Hits
		Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CollisionWorld
		Type: Unity.Physics.CollisionWorld
		Offset in Defining Type: 0x10
		Has Default: False

	Field: From
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x100
		Has Default: False

	Field: To
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x10C
		Has Default: False

	Field: Size
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x118
		Has Default: False

	Field: Rotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x124
		Has Default: False

	Field: CollisionFilter
		Type: Unity.Physics.CollisionFilter
		Offset in Defining Type: 0x134
		Has Default: False

	Field: ShowDebugCasts
		Type: System.Boolean
		Offset in Defining Type: 0x140
		Has Default: False

	Field: DebugOneShot
		Type: System.Boolean
		Offset in Defining Type: 0x141
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B2210
		Ram Offset 0x1827b3410
		Virtual Method Slot: 4
