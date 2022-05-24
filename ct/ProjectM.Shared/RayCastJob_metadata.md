Type: ProjectM.Scripting.RayCastJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Jobs.IJob

	Field: Hits
		Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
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

	Field: CollisionFilter
		Type: Unity.Physics.CollisionFilter
		Offset in Defining Type: 0x118
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BD1DF0
		Ram Offset 0x182bd2ff0
		Virtual Method Slot: 4
