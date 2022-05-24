Type: Raycasting


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void CopyAndSortResults(Unity.Physics.CollisionWorld& collisionWorld, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits, Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult> results)

		System.Int32 length = .Length

		.ResizeUninitialized(length) //(Int32 length)
		ulong local6 = 0

		System.Int32 length2 = .Length

		if (length2 > 0)

		    T item = .Item
		      = .

		    Unity.Collections.NativeArray`1<Unity.Physics.RigidBody> bodies = .Bodies
		    System.Void* local11 = bodies.m_Buffer
		    collisionWorld += collisionWorld

		    .set_Item()
		    local6 += 1

		    System.Int32 length3 = .Length
		endif
        

		Unity.Collections.NativeSortExtension.Sort<ProjectM.Physics.PhysicsCastResult>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void CopyResults(Unity.Physics.CollisionWorld& collisionWorld, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits, Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult> results)

		System.Int32 length = hits.Length

		results.ResizeUninitialized(length) //(Int32 length)
		ulong local4 = 0

		System.Int32 length2 = hits.Length

		if (length2 > 0)

		    T item = .Item
		      = .

		    Unity.Collections.NativeArray`1<Unity.Physics.RigidBody> bodies = .Bodies
		    System.Void* local9 = bodies.m_Buffer
		    collisionWorld += collisionWorld

		    results.set_Item()
		    local4 += 1

		    System.Int32 length3 = hits.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static Unity.Physics.RaycastInput GetRay(UnityEngine.Ray unityRay, System.Int32 rayLength, ProjectM.Physics.CollisionFilterFlags collidesWith)
		System.UInt32 local3 = collidesWith.value__

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 120 = 120

		.set_Start()

		.set_End()
		unityRay.m_Origin = 
		unityRay.m_Direction.y = 
		unityRay. = 
		unityRay. = 
		unityRay. = 
		unityRay. = 
		unityRay. = 
		return unityRay



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static Unity.Physics.RaycastInput GetRay(Unity.Mathematics.float3 start, Unity.Mathematics.float3 end, ProjectM.Physics.CollisionFilterFlags collidesWith)
		System.Int32 120 = 120
		System.Single single = end.z

		.set_Start()
		  = collidesWith.

		.set_End()
		start.x = 0
		start. = 0
		start. = 0
		start. = 0
		start. = 0
		start. = 0
		start. = 0
		return start



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RunBatch(ProjectM.CollisionSystem collisionSystem, Unity.Collections.NativeArray`1<Unity.Physics.RaycastInput> inputs, Unity.Collections.NativeArray`1<System.Boolean> didHit, Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> hits)

		Unity.Physics.CollisionWorld collisionWorldAndComplete = collisionSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.

		if (collisionSystem == 0)

		    Unity.Jobs.IJobParallelForExtensions.Run<ProjectM.Physics.Raycasting/RaycastJob>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean RunSingle(ProjectM.CollisionSystem collisionSystem, Unity.Physics.RaycastInput input, Unity.Physics.RaycastHit& result)
		ulong local3 = 0

		..ctor()

		..ctor()

		..ctor()
		  = input.
		local3.m_value = constant16
		System.Single single = input.Ray.m_Displacement.z
		local3. = 
		Unity.Physics.QueryContext queryContext = input.QueryContext
		local3. = single
		System.UInt32 numColliderKeyBits = input.QueryContext.NumColliderKeyBits
		local3. = queryContext
		  = input.
		local3. = numColliderKeyBits
		  = input.
		local3. = queryContext
		local3. = numColliderKeyBits

		Unity.Physics.CollisionWorld collisionWorldAndComplete = collisionSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.

		if (collisionSystem == 0)

		    Unity.Jobs.IJobParallelForExtensions.Run<ProjectM.Physics.Raycasting/RaycastJob>()
		      = local3.
		      = local3.
		    result.<Fraction>k__BackingField = constant33
		    result.<Material>k__BackingField.Friction = 
		    result.<Position>k__BackingField = 
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()
		    return constant35
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean RunSingle(ProjectM.CollisionSystem collisionSystem, Unity.Physics.RaycastInput input, Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>& allHits)

		Unity.Physics.CollisionWorld collisionWorldAndComplete = collisionSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = input.
		System.Single single = input.Ray.m_Displacement.z
		Unity.Physics.QueryContext queryContext = input.QueryContext
		System.UInt32 numColliderKeyBits = input.QueryContext.NumColliderKeyBits
		  = input.
		  = input.

		if (collisionSystem == 0)

		    Unity.Jobs.IJobExtensions.Run<ProjectM.Physics.Raycasting/RaycastAllJob>()

		    System.Int32 length = allHits.Length
		    System.Boolean local15 = length > 0
		    return local15
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean RunSingleFrontFace(ProjectM.CollisionSystem collisionSystem, Unity.Physics.RaycastInput input, Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>& allHits)

		Unity.Physics.CollisionWorld collisionWorldAndComplete = collisionSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = input.
		System.Single single = input.Ray.m_Displacement.z
		Unity.Physics.QueryContext queryContext = input.QueryContext
		System.UInt32 numColliderKeyBits = input.QueryContext.NumColliderKeyBits
		  = input.
		  = input.

		if (collisionSystem == 0)

		    Unity.Jobs.IJobExtensions.Run<ProjectM.Physics.Raycasting/RaycastAllFrontFaceJob>()

		    System.Int32 length = allHits.Length
		    System.Boolean local15 = length > 0
		    return local15
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean RunSingleFrontFace(Unity.Physics.CollisionWorld collisionWorld, Unity.Physics.RaycastInput input, Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>& allHits)
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = input.
		System.Single single = input.Ray.m_Displacement.z
		Unity.Physics.QueryContext queryContext = input.QueryContext
		System.UInt32 numColliderKeyBits = input.QueryContext.NumColliderKeyBits
		  = input.
		  = input.

		Unity.Jobs.IJobExtensions.Run<ProjectM.Physics.Raycasting/RaycastAllFrontFaceJob>()

		System.Int32 length = allHits.Length
		System.Boolean local13 = length > 0
		return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean Single(Unity.Physics.CollisionWorld& world, Unity.Physics.RaycastInput input, Unity.Physics.RaycastHit& result)
		  = input.
		  = input.
		  = input.

		System.Boolean boolean = world.CastRay()

		if (boolean == False)
		    return boolean
		endif
        
		System.Int32 RigidBodyIndex = result.<RigidBodyIndex>k__BackingField
		return RigidBodyIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean Single(Unity.Physics.CollisionWorld& world, Unity.Physics.RaycastInput input, Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>& allHits)
		  = input.
		  = input.
		  = input.

		System.Boolean boolean = world.CastRay()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean ConeCast(Unity.Physics.CollisionWorld& world, Unity.Mathematics.float3 start, Unity.Mathematics.float3 direction, System.Single radius, System.Single angle, Unity.Physics.CollisionFilter filter, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits, System.Boolean showDebug, System.Boolean debugOneShot)
		ulong local10 = 0
		System.Single local12 =  * 0.5
		System.Single local14 = local12 * 0.017453292
		  = local10.
		  = local10.
		  = local10.

		Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> blobAssetReference = Unity.Physics.PolygonCollider.CreateQuad()

		System.Void* unsafePtr = .GetUnsafePtr()
		System.Single single = direction.z

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		System.Single single2 = start.z

		.set_Start()
		System.Single single3 = start.z

		.set_End()

		System.Boolean boolean = world.CastCollider()

		world.Dispose()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void ConeCastDebug(Unity.Mathematics.float3 start, Unity.Mathematics.float3 direction, System.Single radius, System.Single angle, System.Boolean showDebug, System.Boolean debugOneShot)
		System.Single local6 = angle * 0.5
		System.Single local7 = local6 * 0.017453292

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.RotateY()
		System.Single single = direction.z
		  = quaternion.
		System.Single single2 = start.z
		  =  * .
		  =  * .
		radius = local7
		  =  * .
		local7 = angle
		  =  * .
		local7 = angle
		local7 = angle
		System.Single local12 = angle * 0.5
		System.Single local14 = local12 * 0.017453292
		single2 = radius
		local7 = radius
		local7 = local14

		Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.RotateY(single2) //(Single angle)
		System.Single single3 = direction.z
		single = single2
		  = quaternion2.
		  =  * .
		  =  * .
		  =  * .
		  =  * .
		System.Single single4 = start.z
		single3 = angle

		[instruction error - managed method being called is null]
		single4 = single
		  = single4.

		[instruction error - managed method being called is null]
		  = single4.

		UnityEngine.Color red = UnityEngine.Color.red

		if ( != 0)
		else
		endif
        
		ulong local23 = 0

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		System.Single single5 = red.b

		[instruction error - managed method being called is null]
		System.Single single6 = red.b

		UnityEngine.Color red2 = UnityEngine.Color.red

		if ( == 0)
            goto INSN_181209F1D
        endif

		INSN_181209F1D:

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		System.Single single7 = red2.b

		[instruction error - managed method being called is null]
		System.Single single8 = red2.b

		UnityEngine.Color red3 = UnityEngine.Color.red

		if ( == 0)
            goto INSN_181209FEF
        endif

		INSN_181209FEF:

		UnityEngine.Debug.DrawLine()

		[instruction error - managed method being called is null]
		System.Single single9 = red3.b
		System.Single single10 = start.z

		[instruction error - managed method being called is null]
		  = single10.

		UnityEngine.Color red4 = UnityEngine.Color.red

		if ( != 0)
            goto INSN_18120A0E1
        endif

		INSN_18120A0E1:

		UnityEngine.Debug.DrawLine()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean SphereCast(Unity.Physics.CollisionWorld& world, Unity.Mathematics.float3 start, Unity.Mathematics.float3 end, System.Single radius, Unity.Physics.CollisionFilter filter, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits, System.Boolean showDebug, System.Boolean debugOneShot)
		  = .

		Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> blobAssetReference = Unity.Physics.SphereCollider.Create()

		System.Void* unsafePtr = .GetUnsafePtr()
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		System.Single single = start.z

		.set_Start()
		System.Single single2 = end.z

		.set_End()

		System.Boolean boolean = world.CastCollider()

		world.Dispose()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean OverlappingSphere(Unity.Physics.CollisionWorld& world, Unity.Mathematics.float3 position, System.Single radius, Unity.Physics.CollisionFilter filter, Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> hits, System.Boolean showDebug, System.Boolean debugOneShot)
		ulong local7 = 0
		System.Single single = position.z
		System.Int32 groupIndex = filter.GroupIndex

		System.Boolean boolean = world.CalculateDistance()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean DonutCast(Unity.Physics.CollisionWorld& world, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslations, Unity.Mathematics.float3 start, Unity.Mathematics.float3 end, System.Single radius, System.Single innerRadius, Unity.Physics.CollisionFilter filter, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits, System.Boolean showDebug, System.Boolean debugOneShot)
		  = .

		Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> blobAssetReference = Unity.Physics.SphereCollider.Create()

		System.Void* unsafePtr = .GetUnsafePtr()
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		System.Single single = start.z

		.set_Start()
		System.Single single2 = end.z

		.set_End()

		System.Boolean boolean = world.CastCollider()

		System.Int32 length = world.Length

		T item = world.Item
		  = .

		System.Boolean boolean2 = getTranslations.HasComponent()

		if (boolean2 != False)

		    Unity.Transforms.Translation item2 = getTranslations.Item
		      = item2.

		    T item3 = .Item
		    System.Single single3 = start.z
		      = .

		    if ( > identity)

		        single3.RemoveAt(length) //(Int32 index)
		    endif
            

		    getTranslations.Dispose()

		    System.Int32 length2 = getTranslations.Length
		    System.Boolean local31 = length2 > 0
		    return local31



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean OverlappingDonutCast(Unity.Physics.CollisionWorld& world, Unity.Mathematics.float3 position, System.Single radius, System.Single innerRadius, Unity.Physics.CollisionFilter filter, Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> hits, System.Boolean showDebug, System.Boolean debugOneShot)
		ulong local8 = 0
		System.Single single = position.z
		  = single.

		System.Boolean boolean = world.CalculateDistance()

		System.Int32 length = world.Length
		System.Single single2 = position.z

		T item = .Item
		  = .

		System.Double double = System.Math.Pow()

		T item2 = .Item
		  = .

		System.Double double2 = System.Math.Pow()
		ulong local22 = 0

		if (innerRadius > local22)

		    .RemoveAt(length) //(Int32 index)
		endif
        

		System.Int32 length2 = .Length
		length = length2

		.RemoveAt(length) //(Int32 index)

		System.Int32 length3 = .Length
		System.Boolean local25 = length3 > 0
		return local25



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitsToPhysicsParent(Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits)
		ulong local2 = 0

		System.Int32 length = hits.Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    System.Boolean boolean = getPhysicsParent.HasComponent()

		    if (boolean != False)

		        ProjectM.Physics.PhysicsParent item2 = getPhysicsParent.Item

		        hits.set_Item()
		    endif
            
		    local2 += 1

		    System.Int32 length2 = hits.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitsToPhysicsParent(Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent, Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> hits)
		ulong local2 = 0

		System.Int32 length = hits.Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    System.Boolean boolean = getPhysicsParent.HasComponent()

		    if (boolean != False)

		        ProjectM.Physics.PhysicsParent item2 = getPhysicsParent.Item

		        hits.set_Item()
		    endif
            
		    local2 += 1

		    System.Int32 length2 = hits.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitsToPhysicsParent(Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent, Unity.Collections.NativeList`1<Unity.Physics.RaycastHit> hits)
		ulong local2 = 0

		System.Int32 length = hits.Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    System.Boolean boolean = getPhysicsParent.HasComponent()

		    if (boolean != False)

		        ProjectM.Physics.PhysicsParent item2 = getPhysicsParent.Item

		        hits.set_Item()
		    endif
            
		    local2 += 1

		    System.Int32 length2 = hits.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitsToPhysicsParent(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits)
		ulong local2 = 0

		System.Int32 length = hits.Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    System.Boolean boolean = .HasComponent<ProjectM.Physics.PhysicsParent>()

		    if (boolean != False)

		        ProjectM.Physics.PhysicsParent componentData = .GetComponentData<ProjectM.Physics.PhysicsParent>()

		        hits.set_Item()
		    endif
            
		    local2 += 1

		    System.Int32 length2 = hits.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitsToPhysicsParent(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> hits)
		ulong local2 = 0

		System.Int32 length = hits.Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    System.Boolean boolean = .HasComponent<ProjectM.Physics.PhysicsParent>()

		    if (boolean != False)

		        ProjectM.Physics.PhysicsParent componentData = .GetComponentData<ProjectM.Physics.PhysicsParent>()

		        hits.set_Item()
		    endif
            
		    local2 += 1

		    System.Int32 length2 = hits.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitsToPhysicsParent(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeList`1<Unity.Physics.RaycastHit> hits)
		ulong local2 = 0

		System.Int32 length = hits.Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    System.Boolean boolean = .HasComponent<ProjectM.Physics.PhysicsParent>()

		    if (boolean != False)

		        ProjectM.Physics.PhysicsParent componentData = .GetComponentData<ProjectM.Physics.PhysicsParent>()

		        hits.set_Item()
		    endif
            
		    local2 += 1

		    System.Int32 length2 = hits.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitToPhysicsParent(Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent, Unity.Physics.ColliderCastHit& hit)
		Unity.Entities.Entity Entity = hit.<Entity>k__BackingField

		System.Boolean boolean = getPhysicsParent.HasComponent(Entity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity Entity2 = hit.<Entity>k__BackingField

		    ProjectM.Physics.PhysicsParent item = getPhysicsParent.Item
		    hit.<Entity>k__BackingField = item
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitToPhysicsParent(Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent, Unity.Physics.DistanceHit& hit)
		Unity.Entities.Entity Entity = hit.<Entity>k__BackingField

		System.Boolean boolean = getPhysicsParent.HasComponent(Entity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity Entity2 = hit.<Entity>k__BackingField

		    ProjectM.Physics.PhysicsParent item = getPhysicsParent.Item
		    hit.<Entity>k__BackingField = item
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitToPhysicsParent(Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent, Unity.Physics.RaycastHit& hit)
		Unity.Entities.Entity Entity = hit.<Entity>k__BackingField

		System.Boolean boolean = getPhysicsParent.HasComponent(Entity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity Entity2 = hit.<Entity>k__BackingField

		    ProjectM.Physics.PhysicsParent item = getPhysicsParent.Item
		    hit.<Entity>k__BackingField = item
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitToPhysicsParent(Unity.Entities.EntityManager entityManager, Unity.Physics.ColliderCastHit& hit)
		Unity.Entities.Entity Entity = hit.<Entity>k__BackingField

		System.Boolean boolean = .HasComponent<ProjectM.Physics.PhysicsParent>(Entity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity Entity2 = hit.<Entity>k__BackingField

		    ProjectM.Physics.PhysicsParent componentData = .GetComponentData<ProjectM.Physics.PhysicsParent>(Entity2) //(Entity entity)
		    hit.<Entity>k__BackingField = componentData
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitToPhysicsParent(Unity.Entities.EntityManager entityManager, Unity.Physics.DistanceHit& hit)
		Unity.Entities.Entity Entity = hit.<Entity>k__BackingField

		System.Boolean boolean = .HasComponent<ProjectM.Physics.PhysicsParent>(Entity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity Entity2 = hit.<Entity>k__BackingField

		    ProjectM.Physics.PhysicsParent componentData = .GetComponentData<ProjectM.Physics.PhysicsParent>(Entity2) //(Entity entity)
		    hit.<Entity>k__BackingField = componentData
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapHitToPhysicsParent(Unity.Entities.EntityManager entityManager, Unity.Physics.RaycastHit& hit)
		Unity.Entities.Entity Entity = hit.<Entity>k__BackingField

		System.Boolean boolean = .HasComponent<ProjectM.Physics.PhysicsParent>(Entity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity Entity2 = hit.<Entity>k__BackingField

		    ProjectM.Physics.PhysicsParent componentData = .GetComponentData<ProjectM.Physics.PhysicsParent>(Entity2) //(Entity entity)
		    hit.<Entity>k__BackingField = componentData
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void RemapPhysicsCastResults(Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent, Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult> results)
		ulong local2 = 0

		System.Int32 length = results.Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    System.Boolean boolean = getPhysicsParent.HasComponent()

		    if (boolean != False)

		        ProjectM.Physics.PhysicsParent item2 = getPhysicsParent.Item

		        results.set_Item()
		    endif
            
		    local2 += 1

		    System.Int32 length2 = results.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void SphereCastDebug(Unity.Mathematics.float3 start, Unity.Mathematics.float3 end, System.Single radius, System.Boolean showDebug, System.Boolean debugOneShot)

		if (showDebug != False)
		    System.Single single = start.z

		    [instruction error - managed method being called is null]
		      = single.
		    System.Single single2 = end.z

		    [instruction error - managed method being called is null]
		      = single2.

		    UnityEngine.Color magenta = UnityEngine.Color.magenta

		    if ( != 0)
		    else
		    endif
            

		    UnityEngine.Debug.DrawLine()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean SphereCast(Unity.Physics.CollisionWorld& world, Unity.Mathematics.float3 start, Unity.Mathematics.float3 end, System.Single radius, Unity.Physics.CollisionFilter filter, Unity.Physics.ColliderCastHit& hit, System.Boolean showDebug, System.Boolean debugOneShot)
		  = .

		Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> blobAssetReference = Unity.Physics.SphereCollider.Create()

		System.Void* unsafePtr = .GetUnsafePtr()
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		System.Single single = start.z

		.set_Start()
		System.Single single2 = end.z

		.set_End()

		System.Boolean boolean = world.CastCollider()

		world.Dispose()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean BoxCast(Unity.Physics.CollisionWorld& world, Unity.Mathematics.float3 start, Unity.Mathematics.float3 end, Unity.Mathematics.quaternion orientation, Unity.Mathematics.float3 size, Unity.Physics.CollisionFilter filter, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits, System.Boolean showDebug, System.Boolean debugOneShot)
		  = .
		ulong local12 = 0
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		  = .

		Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> blobAssetReference = Unity.Physics.BoxCollider.Create()

		System.Void* unsafePtr = .GetUnsafePtr()
		System.Single single = start.z

		.set_Start()
		System.Single single2 = end.z

		.set_End()

		System.Boolean boolean = world.CastCollider()

		world.Dispose()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Single GetHeight(Unity.Mathematics.float2 pos, Unity.Physics.CollisionWorld& collisionWorld, ProjectM.Physics.CollisionFilterFlags collidesWith, System.Single defaultHeight)
		System.UInt32 local4 = collidesWith.value__

		System.Single heightSingle = ProjectM.Physics.Raycasting.GetHeightSingle()

		System.Single heightSingle2 = ProjectM.Physics.Raycasting.GetHeightSingle()

		[instruction error - managed method being called is null]

		if (Raycasting == 0)

		    if (heightSingle <= heightSingle2)
		    else
		        heightSingle2 = heightSingle
		    endif
            
		    return heightSingle2



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean TryGetHeight(Unity.Mathematics.float3 pos, Unity.Physics.CollisionWorld& collisionWorld, ProjectM.Physics.CollisionFilterFlags collidesWith, System.Single& height, System.Single defaultHeight)
		System.UInt32 local5 = collidesWith.value__
		  = .

		System.Boolean boolean = ProjectM.Physics.Raycasting.TryGetHeightSingle()
		  = .
		System.Single single = pos.z

		System.Boolean boolean2 = ProjectM.Physics.Raycasting.TryGetHeightSingle()

		[instruction error - managed method being called is null]

		if (boolean2 == False)

		    if ( > )
		    endif
            
		endif
        
		height.m_value = 
		boolean2 = boolean
		return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Single GetHeightSingle(Unity.Mathematics.float2 pos, Unity.Physics.CollisionWorld& collisionWorld, ProjectM.Physics.CollisionFilterFlags collidesWith, System.Single defaultHeight)
		System.UInt32 local4 = collidesWith.value__
		ulong local5 = 0
		System.Int32 120 = 120

		.set_Start()

		.set_End()

		System.Boolean boolean = collisionWorld.CastRay()

		if (boolean != False)
		else
		endif
        
		return defaultHeight



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Boolean TryGetHeightSingle(Unity.Mathematics.float3 pos, Unity.Physics.CollisionWorld& collisionWorld, ProjectM.Physics.CollisionFilterFlags collidesWith, System.Single& height, System.Single defaultHeight)
		System.UInt32 local5 = collidesWith.value__
		ulong local6 = 0
		System.Single single = pos.z
		System.Int32 120 = 120
		System.Single single2 = pos.z

		.set_Start()

		.set_End()

		System.Boolean boolean = collisionWorld.CastRay()
		height.m_value = 0

		if (boolean != False)
		    System.Boolean local16 =  <= 0
		endif
        
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static Unity.Physics.RaycastInput GetRaycastInput(Unity.Mathematics.float2 pos, ProjectM.Physics.CollisionFilterFlags collidesWith)
		ulong local2 = 0
		System.Int32 120 = 120

		.Start = local2

		.End = local2
		pos.x = constant7
		pos. = constant7
		pos. = 
		pos. = constant7
		pos. = 
		pos. = constant7
		pos. = 
		return pos



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static Unity.Physics.RaycastInput GetRaycastInput(Unity.Mathematics.float3 pos, ProjectM.Physics.CollisionFilterFlags collidesWith)
		  = collidesWith.
		ulong local2 = 0
		System.Int32 120 = 120
		  = collidesWith.

		.Start = local2

		.End = local2
		pos.x = 
		pos. = 
		pos. = 
		pos. = 
		pos. = 
		pos. = 
		pos. = 
		return pos



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.Raycasting
	static System.Void .cctor()
		. = local1
		return


