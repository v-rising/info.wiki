Type: ProjectM.ColliderPicking:
	Base Class: 
		System.Object

	Interfaces:

	Method: CompareColliders:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D24150
		Ram Offset 0x182d25350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blobColliderA
			Type: Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider>
			Default Value: 
		Parameter 1:
			Name: colliderTranslationA
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 2:
			Name: childColliderB
			Type: Unity.Physics.ChildCollider
			Default Value: 
	Method: ComparePolygonColliders:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D244A0
		Ram Offset 0x182d256a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: colliderA
			Type: Unity.Physics.PolygonCollider
			Default Value: 
		Parameter 1:
			Name: colliderB
			Type: Unity.Physics.PolygonCollider
			Default Value: 
	Method: AlmostEquals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D240E0
		Ram Offset 0x182d252e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: valueA
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: valueB
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: AlmostEquals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D24070
		Ram Offset 0x182d25270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: valueA
			Type: Unity.Mathematics.float4
			Default Value: 
		Parameter 1:
			Name: valueB
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: TryCreateColliderBlob:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D24DB0
		Ram Offset 0x182d25fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: physicsShape
			Type: Unity.Physics.Authoring.PhysicsShapeAuthoring
			Default Value: 
		Parameter 1:
			Name: collider
			Type: Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider>
			Default Value: 
	Method: GetMaterial:
		Accessibility: Private
		Return Type: Unity.Physics.Material
		File Offset 0x02D247F0
		Ram Offset 0x182d259f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: shape
			Type: Unity.Physics.Authoring.PhysicsShapeAuthoring
			Default Value: 
	Method: GetPlanePoints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D24920
		Ram Offset 0x182d25b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: center
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: size
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: orientation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 3:
			Name: vertex0
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: vertex1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: vertex2
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: vertex3
			Type: Unity.Mathematics.float3
			Default Value: 