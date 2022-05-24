Type: ProjectM.Physics.Raycasting:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Physics.Raycasting/RaycastJob
		ProjectM.Physics.Raycasting/RaycastAllJob
		ProjectM.Physics.Raycasting/RaycastAllFrontFaceJob

	Static Field: DefaultHeight
		Type: System.Int32
		Offset in Defining Type: 0x87B20
		Has Default: True
		Default Value: -50

	Static Field: MinHeight
		Type: System.Int32
		Offset in Defining Type: 0x87D46
		Has Default: True
		Default Value: -50

	Static Field: MaxHeight
		Type: System.Int32
		Offset in Defining Type: 0x74D7008
		Has Default: True
		Default Value: 50

	Static Field: RAYCAST_OFFSET
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x74D864C
		Has Default: False

	Method: CopyAndSortResults:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BD34D0
		Ram Offset 0x182bd46d0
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
		File Offset 0x02BD3710
		Ram Offset 0x182bd4910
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
		File Offset 0x02BD4010
		Ram Offset 0x182bd5210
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
		File Offset 0x02BD4220
		Ram Offset 0x182bd5420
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
		File Offset 0x02BD5790
		Ram Offset 0x182bd6990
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
		File Offset 0x02BD5DA0
		Ram Offset 0x182bd6fa0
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
		File Offset 0x02BD6120
		Ram Offset 0x182bd7320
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
		File Offset 0x02BD5940
		Ram Offset 0x182bd6b40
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
		File Offset 0x02BD5B80
		Ram Offset 0x182bd6d80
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
		File Offset 0x02BD63D0
		Ram Offset 0x182bd75d0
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
		File Offset 0x02BD6360
		Ram Offset 0x182bd7560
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
		File Offset 0x02BD2EC0
		Ram Offset 0x182bd40c0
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
		File Offset 0x02BD26A0
		Ram Offset 0x182bd38a0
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
		File Offset 0x02BD65C0
		Ram Offset 0x182bd77c0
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
		File Offset 0x02BD4930
		Ram Offset 0x182bd5b30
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
		File Offset 0x02BD38F0
		Ram Offset 0x182bd4af0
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
		File Offset 0x02BD45F0
		Ram Offset 0x182bd57f0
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
		File Offset 0x02BD4FE0
		Ram Offset 0x182bd61e0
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
		File Offset 0x02BD4E50
		Ram Offset 0x182bd6050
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
		File Offset 0x02BD5300
		Ram Offset 0x182bd6500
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
		File Offset 0x02BD4CC0
		Ram Offset 0x182bd5ec0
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
		File Offset 0x02BD5170
		Ram Offset 0x182bd6370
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
		File Offset 0x02BD5490
		Ram Offset 0x182bd6690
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
		File Offset 0x02BD4B60
		Ram Offset 0x182bd5d60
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
		File Offset 0x02BD4A70
		Ram Offset 0x182bd5c70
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
		File Offset 0x02BD49F0
		Ram Offset 0x182bd5bf0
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
		File Offset 0x02BD4AF0
		Ram Offset 0x182bd5cf0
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
		File Offset 0x02BD4BE0
		Ram Offset 0x182bd5de0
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
		File Offset 0x02BD4C50
		Ram Offset 0x182bd5e50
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
		File Offset 0x02BD5620
		Ram Offset 0x182bd6820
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
		File Offset 0x02BD6450
		Ram Offset 0x182bd7650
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
		File Offset 0x02BD6800
		Ram Offset 0x182bd7a00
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
		File Offset 0x02BD2440
		Ram Offset 0x182bd3640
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
		File Offset 0x02BD3EC0
		Ram Offset 0x182bd50c0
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
		File Offset 0x02BD6C50
		Ram Offset 0x182bd7e50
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
		File Offset 0x02BD3CB0
		Ram Offset 0x182bd4eb0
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
		File Offset 0x02BD6A40
		Ram Offset 0x182bd7c40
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
		File Offset 0x02BD4490
		Ram Offset 0x182bd5690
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
		File Offset 0x02BD4330
		Ram Offset 0x182bd5530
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
		File Offset 0x02BD6E10
		Ram Offset 0x182bd8010
		Virtual Method Slot: 65535
