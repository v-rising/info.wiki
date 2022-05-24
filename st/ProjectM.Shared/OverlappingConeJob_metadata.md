Type: ProjectM.Scripting.OverlappingConeJob:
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

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x100
		Has Default: False

	Field: Direction
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x10C
		Has Default: False

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x118
		Has Default: False

	Field: Angle
		Type: System.Single
		Offset in Defining Type: 0x11C
		Has Default: False

	Field: CollisionFilter
		Type: Unity.Physics.CollisionFilter
		Offset in Defining Type: 0x120
		Has Default: False

	Field: ShowDebugCasts
		Type: System.Boolean
		Offset in Defining Type: 0x12C
		Has Default: False

	Field: DebugOneShot
		Type: System.Boolean
		Offset in Defining Type: 0x12D
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D35050
		Ram Offset 0x181d35c50
		Virtual Method Slot: 4
