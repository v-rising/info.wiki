Type: ProjectM.Scripting.PhysicsData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: CollisionWorld
		Type: Unity.Physics.CollisionWorld
		Offset in Defining Type: 0x0
		Has Default: False

	Field: DistanceHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.DistanceHit>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: ColliderCastHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
		Offset in Defining Type: 0x100
		Has Default: False

	Field: RaycastHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: ShowDebugCasts
		Type: System.Boolean
		Offset in Defining Type: 0x120
		Has Default: False

	Method: SetFrameData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03875720
		Ram Offset 0x183876920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: distanceHits
			Type: Unity.Collections.NativeList`1<Unity.Physics.DistanceHit>
			Default Value: 
		Parameter 2:
			Name: colliderCastHits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
		Parameter 3:
			Name: raycastHits
			Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
			Default Value: 
		Parameter 4:
			Name: showDebugCasts
			Type: System.Boolean
			Default Value: 