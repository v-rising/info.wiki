Type: ProjectM.Physics.Raycasting:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Physics.Raycasting/RaycastJob
		ProjectM.Physics.Raycasting/RaycastAllJob
		ProjectM.Physics.Raycasting/RaycastAllFrontFaceJob

	Static Field: RAYCAST_OFFSET
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x2FD66
		Has Default: False

	Static Field: DefaultHeight
		Type: System.Int32
		Offset in Defining Type: 0x2FD73
		Has Default: True
		Default Value: -50

	Static Field: MaxHeight
		Type: System.Int32
		Offset in Defining Type: 0x2FD80
		Has Default: True
		Default Value: 50

	Static Field: MinHeight
		Type: System.Int32
		Offset in Defining Type: 0x7517984
		Has Default: True
		Default Value: -50

	Method: CopyAndSortResults:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01209B90
		Ram Offset 0x18120a790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
		Parameter 2:
			Name: results
			Type: Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult>
			Default Value: 
	Method: CopyResults:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01209DD0
		Ram Offset 0x18120a9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
		Parameter 2:
			Name: results
			Type: Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult>
			Default Value: 
	Method: GetRay:
		Accessibility: Public
		Return Type: Unity.Physics.RaycastInput
		File Offset 0x0120A6D0
		Ram Offset 0x18120b2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unityRay
			Type: UnityEngine.Ray
			Default Value: 
		Parameter 1:
			Name: rayLength
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
	Method: GetRay:
		Accessibility: Public
		Return Type: Unity.Physics.RaycastInput
		File Offset 0x0120A8E0
		Ram Offset 0x18120b4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
	Method: RunBatch:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120BE50
		Ram Offset 0x18120ca50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionSystem
			Type: ProjectM.CollisionSystem
			Default Value: 
		Parameter 1:
			Name: inputs
			Type: Unity.Collections.NativeArray`1<Unity.Physics.RaycastInput>
			Default Value: 
		Parameter 2:
			Name: didHit
			Type: Unity.Collections.NativeArray`1<System.Boolean>
			Default Value: 
		Parameter 3:
			Name: hits
			Type: Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit>
			Default Value: 
	Method: RunSingle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120C460
		Ram Offset 0x18120d060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionSystem
			Type: ProjectM.CollisionSystem
			Default Value: 
		Parameter 1:
			Name: input
			Type: Unity.Physics.RaycastInput
			Default Value: 
		Parameter 2:
			Name: result
			Type: Unity.Physics.RaycastHit
			Default Value: 
	Method: RunSingle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120C7E0
		Ram Offset 0x18120d3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionSystem
			Type: ProjectM.CollisionSystem
			Default Value: 
		Parameter 1:
			Name: input
			Type: Unity.Physics.RaycastInput
			Default Value: 
		Parameter 2:
			Name: allHits
			Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
			Default Value: 
	Method: RunSingleFrontFace:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120C000
		Ram Offset 0x18120cc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionSystem
			Type: ProjectM.CollisionSystem
			Default Value: 
		Parameter 1:
			Name: input
			Type: Unity.Physics.RaycastInput
			Default Value: 
		Parameter 2:
			Name: allHits
			Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
			Default Value: 
	Method: RunSingleFrontFace:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120C240
		Ram Offset 0x18120ce40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: input
			Type: Unity.Physics.RaycastInput
			Default Value: 
		Parameter 2:
			Name: allHits
			Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
			Default Value: 
	Method: Single:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120CA90
		Ram Offset 0x18120d690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: input
			Type: Unity.Physics.RaycastInput
			Default Value: 
		Parameter 2:
			Name: result
			Type: Unity.Physics.RaycastHit
			Default Value: 
	Method: Single:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120CA20
		Ram Offset 0x18120d620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: input
			Type: Unity.Physics.RaycastInput
			Default Value: 
		Parameter 2:
			Name: allHits
			Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
			Default Value: 
	Method: ConeCast:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01209580
		Ram Offset 0x18120a180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: direction
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: angle
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: filter
			Type: Unity.Physics.CollisionFilter
			Default Value: 
		Parameter 6:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
		Parameter 7:
			Name: showDebug
			Type: System.Boolean
			Default Value: False
		Parameter 8:
			Name: debugOneShot
			Type: System.Boolean
			Default Value: False
	Method: ConeCastDebug:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01208D60
		Ram Offset 0x181209960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: direction
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: angle
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: showDebug
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: debugOneShot
			Type: System.Boolean
			Default Value: 
	Method: SphereCast:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120CC80
		Ram Offset 0x18120d880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: end
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: filter
			Type: Unity.Physics.CollisionFilter
			Default Value: 
		Parameter 5:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
		Parameter 6:
			Name: showDebug
			Type: System.Boolean
			Default Value: False
		Parameter 7:
			Name: debugOneShot
			Type: System.Boolean
			Default Value: False
	Method: OverlappingSphere:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120AFF0
		Ram Offset 0x18120bbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: filter
			Type: Unity.Physics.CollisionFilter
			Default Value: 
		Parameter 4:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.DistanceHit>
			Default Value: 
		Parameter 5:
			Name: showDebug
			Type: System.Boolean
			Default Value: False
		Parameter 6:
			Name: debugOneShot
			Type: System.Boolean
			Default Value: False
	Method: DonutCast:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01209FB0
		Ram Offset 0x18120abb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: getTranslations
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
			Default Value: 
		Parameter 2:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: end
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: innerRadius
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: filter
			Type: Unity.Physics.CollisionFilter
			Default Value: 
		Parameter 7:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
		Parameter 8:
			Name: showDebug
			Type: System.Boolean
			Default Value: False
		Parameter 9:
			Name: debugOneShot
			Type: System.Boolean
			Default Value: False
	Method: OverlappingDonutCast:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120ACB0
		Ram Offset 0x18120b8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: innerRadius
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: filter
			Type: Unity.Physics.CollisionFilter
			Default Value: 
		Parameter 5:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.DistanceHit>
			Default Value: 
		Parameter 6:
			Name: showDebug
			Type: System.Boolean
			Default Value: False
		Parameter 7:
			Name: debugOneShot
			Type: System.Boolean
			Default Value: False
	Method: RemapHitsToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B6A0
		Ram Offset 0x18120c2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getPhysicsParent
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent>
			Default Value: 
		Parameter 1:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
	Method: RemapHitsToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B510
		Ram Offset 0x18120c110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getPhysicsParent
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent>
			Default Value: 
		Parameter 1:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.DistanceHit>
			Default Value: 
	Method: RemapHitsToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B9C0
		Ram Offset 0x18120c5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getPhysicsParent
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent>
			Default Value: 
		Parameter 1:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
			Default Value: 
	Method: RemapHitsToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B380
		Ram Offset 0x18120bf80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
	Method: RemapHitsToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B830
		Ram Offset 0x18120c430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.DistanceHit>
			Default Value: 
	Method: RemapHitsToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120BB50
		Ram Offset 0x18120c750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
			Default Value: 
	Method: RemapHitToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B220
		Ram Offset 0x18120be20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getPhysicsParent
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent>
			Default Value: 
		Parameter 1:
			Name: hit
			Type: Unity.Physics.ColliderCastHit
			Default Value: 
	Method: RemapHitToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B130
		Ram Offset 0x18120bd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getPhysicsParent
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent>
			Default Value: 
		Parameter 1:
			Name: hit
			Type: Unity.Physics.DistanceHit
			Default Value: 
	Method: RemapHitToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B0B0
		Ram Offset 0x18120bcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getPhysicsParent
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent>
			Default Value: 
		Parameter 1:
			Name: hit
			Type: Unity.Physics.RaycastHit
			Default Value: 
	Method: RemapHitToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B1B0
		Ram Offset 0x18120bdb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: hit
			Type: Unity.Physics.ColliderCastHit
			Default Value: 
	Method: RemapHitToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B2A0
		Ram Offset 0x18120bea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: hit
			Type: Unity.Physics.DistanceHit
			Default Value: 
	Method: RemapHitToPhysicsParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120B310
		Ram Offset 0x18120bf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: hit
			Type: Unity.Physics.RaycastHit
			Default Value: 
	Method: RemapPhysicsCastResults:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120BCE0
		Ram Offset 0x18120c8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getPhysicsParent
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent>
			Default Value: 
		Parameter 1:
			Name: results
			Type: Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult>
			Default Value: 
	Method: SphereCastDebug:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0120CB10
		Ram Offset 0x18120d710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: showDebug
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: debugOneShot
			Type: System.Boolean
			Default Value: 
	Method: SphereCast:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120CEC0
		Ram Offset 0x18120dac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: end
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: filter
			Type: Unity.Physics.CollisionFilter
			Default Value: 
		Parameter 5:
			Name: hit
			Type: Unity.Physics.ColliderCastHit
			Default Value: 
		Parameter 6:
			Name: showDebug
			Type: System.Boolean
			Default Value: False
		Parameter 7:
			Name: debugOneShot
			Type: System.Boolean
			Default Value: False
	Method: BoxCast:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01208B00
		Ram Offset 0x181209700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: end
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: orientation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 4:
			Name: size
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: filter
			Type: Unity.Physics.CollisionFilter
			Default Value: 
		Parameter 6:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
		Parameter 7:
			Name: showDebug
			Type: System.Boolean
			Default Value: False
		Parameter 8:
			Name: debugOneShot
			Type: System.Boolean
			Default Value: False
	Method: GetHeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0120A580
		Ram Offset 0x18120b180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
		Parameter 3:
			Name: defaultHeight
			Type: System.Single
			Default Value: -50
	Method: TryGetHeight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0120D310
		Ram Offset 0x18120df10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
		Parameter 3:
			Name: height
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: defaultHeight
			Type: System.Single
			Default Value: -50
	Method: GetHeightSingle:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0120A370
		Ram Offset 0x18120af70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
		Parameter 3:
			Name: defaultHeight
			Type: System.Single
			Default Value: -50
	Method: TryGetHeightSingle:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0120D100
		Ram Offset 0x18120dd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
		Parameter 3:
			Name: height
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: defaultHeight
			Type: System.Single
			Default Value: -50
	Method: GetRaycastInput:
		Accessibility: Public
		Return Type: Unity.Physics.RaycastInput
		File Offset 0x0120AB50
		Ram Offset 0x18120b750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
	Method: GetRaycastInput:
		Accessibility: Public
		Return Type: Unity.Physics.RaycastInput
		File Offset 0x0120A9F0
		Ram Offset 0x18120b5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: collidesWith
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0120D4D0
		Ram Offset 0x18120e0d0
		Virtual Method Slot: 65535
