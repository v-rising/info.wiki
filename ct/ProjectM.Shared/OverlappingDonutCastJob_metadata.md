Type: ProjectM.Scripting.OverlappingDonutCastJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Jobs.IJob

	Field: Hits
		Type: Unity.Collections.NativeList`1<Unity.Physics.DistanceHit>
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

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x10C
		Has Default: False

	Field: InnerRadius
		Type: System.Single
		Offset in Defining Type: 0x110
		Has Default: False

	Field: CollisionFilter
		Type: Unity.Physics.CollisionFilter
		Offset in Defining Type: 0x114
		Has Default: False

	Field: ShowDebugCasts
		Type: System.Boolean
		Offset in Defining Type: 0x120
		Has Default: False

	Field: DebugOneShot
		Type: System.Boolean
		Offset in Defining Type: 0x121
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x038701F0
		Ram Offset 0x1838713f0
		Virtual Method Slot: 4
