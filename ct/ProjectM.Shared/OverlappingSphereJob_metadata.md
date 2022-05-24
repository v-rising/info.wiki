Type: ProjectM.Scripting.OverlappingSphereJob:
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

	Field: CollisionFilter
		Type: Unity.Physics.CollisionFilter
		Offset in Defining Type: 0x110
		Has Default: False

	Field: ShowDebugCasts
		Type: System.Boolean
		Offset in Defining Type: 0x11C
		Has Default: False

	Field: DebugOneShot
		Type: System.Boolean
		Offset in Defining Type: 0x11D
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03870340
		Ram Offset 0x183871540
		Virtual Method Slot: 4
