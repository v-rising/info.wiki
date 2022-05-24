Type: ProjectM.ColliderPicking:
	Base Class: 
		System.Object

	Interfaces:

	Method: CompareColliders:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013C34B0
		Ram Offset 0x1813c40b0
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
		File Offset 0x013C3800
		Ram Offset 0x1813c4400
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
		File Offset 0x013C3440
		Ram Offset 0x1813c4040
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
		File Offset 0x013C33D0
		Ram Offset 0x1813c3fd0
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
		File Offset 0x013C4110
		Ram Offset 0x1813c4d10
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
		File Offset 0x013C3B50
		Ram Offset 0x1813c4750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: shape
			Type: Unity.Physics.Authoring.PhysicsShapeAuthoring
			Default Value: 
	Method: GetPlanePoints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C3C80
		Ram Offset 0x1813c4880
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