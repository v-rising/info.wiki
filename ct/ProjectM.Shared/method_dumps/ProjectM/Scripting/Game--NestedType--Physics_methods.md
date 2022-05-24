Type: Physics


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static System.Void RemoveTrigger(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.TriggerId triggerId)

		System.Boolean boolean = game.HasComponent<ProjectM.Scripting.Trigger>()

		if (boolean != False)

		    game.Destroy()
		    return
		endif
        

		System.String string = System.String.Format("Tried to remove trigger: {0} but it doesn't exists.", boolean) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static ProjectM.Scripting.TriggerId CreateSphereTrigger(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity self, ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate callback, Unity.Entities.Entity contextEntity, System.Single radius, ProjectM.Scripting.HitFilter hitFilter, Unity.Mathematics.float3 offset, System.Boolean collideWithTerrain)
		ulong local8 = 0

		System.Boolean boolean = game.HasComponent<Unity.Transforms.Translation>(contextEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.World world = game.World

		    ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		    System.Int32 triggerFunctionHash = existingSystem.GetTriggerFunctionHash(callback) //(TriggerCallbackDelegate function)

		    Unity.Entities.Entity entity = existingSystem.CreateEntity()

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Trigger' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Trigger_OverlappingSphere' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Attach' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)

		    System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Translation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		    ulong local34 = 0

		    ..ctor(componentType, componentType2, componentType3, componentType4) //(ComponentType a, ComponentType b, ComponentType c, ComponentType d)

		    .AddComponents()
		      = componentType4.

		    .SetComponentData<ProjectM.Scripting.Trigger>()

		    .SetComponentData<ProjectM.Attach>()

		    .SetComponentData<ProjectM.Scripting.Trigger_OverlappingSphere>()
		    return entity
		endif
        

		System.String string = System.String.Format("{0} doesn't have a Translation component which is required if attaching a trigger on it.", boolean) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static System.Void SphereTrigger(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity self, ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate callback, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 startPosition, System.Single radius, ProjectM.Scripting.HitFilter hitFilter)

		if (constant2 == 0)
		endif
        

		Unity.Entities.World world = game.World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()

		System.Int32 triggerFunctionHash = existingSystem.GetTriggerFunctionHash(callback) //(TriggerCallbackDelegate function)

		if (callback <= 3)
            goto INSN_181CEEFD1
        endif

		System.Boolean boolean = game.HasComponent<ProjectM.Team>(contextEntity) //(Entity entity)

		if (boolean != False)
            goto INSN_181CEEFD1
        endif

		System.String string = System.String.Format("Unable to add trigger. {0} doesn't have a team component but the hit filter checks for allies or enemies.", boolean) //(String format, Object arg0)
		ulong local17 = 0

		UnityEngine.Debug.LogError(string) //(Object message)
		return

		INSN_181CEEFD1:
		ulong local18 = 0
		  = string.

		local18.Add(local17) //(T& value)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static System.Void SphereTrigger(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity self, System.Int32 functionHash, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 startPosition, System.Single radius, ProjectM.Scripting.HitFilter hitFilter)
		ulong local7 = 0

		if ( > 3)

		    System.Boolean boolean = game.HasComponent<ProjectM.Team>(contextEntity) //(Entity entity)

		    if (boolean == False)

		        System.String string = System.String.Format("Unable to add trigger. {0} doesn't have a team component but the hit filter checks for allies or enemies.", boolean) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    else
		        ulong local12 = 0
		          = local7.
		        ulong local13 = 0

		        local12.Add()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInSphere(ProjectM.Scripting.ClientGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, System.Single radius, ProjectM.Scripting.HitFilter hitFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		ulong local7 = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()
		game.DependenciesInitialized = constant5
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInSphere(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, System.Single radius, ProjectM.Scripting.HitFilter hitFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		ulong local7 = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()
		game.DependenciesInitialized = constant5
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInSphere(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, System.Single radius, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		. = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()
		game.DependenciesInitialized = constant6
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInSphere(ProjectM.Scripting.ClientGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, System.Single radius, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		. = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()
		game.DependenciesInitialized = constant6
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInSphere(ProjectM.Scripting.PhysicsData& physicsData, Unity.Entities.EntityManager entityManager, ProjectM.TeamCheckerMain teamChecker, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, System.Single radius, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		ulong local10 = 0

		.Clear()
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = local10.
		  = local10.
		  = local10.
		  = local10.
		  = local10.
		  = local10.
		  = local10.
		  = local10.
		  = entityManager.
		System.Int32 128 = 128

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.OverlappingSphereJob>()

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = teamChecker.Length

		..ctor()
		ulong local15 = 0

		System.Int32 length2 = .Length

		if (length2 > 0)

		    T item = .Item
		      = .
		      = contextEntity.

		    System.Boolean boolean = ProjectM.Scripting.HitFilterUtility.Check()

		    if (boolean != False)

		        if ( == 0)

		            T item2 = teamChecker.Item
		              = .
		              = .
		              = .

		            System.Boolean boolean2 = ProjectM.Scripting.Game/Physics.CheckBlockSpellCollision()

		            if (boolean2 == False)
                        goto INSN_181CEECF5
                    endif
		        endif
                
		        ulong local23 = 0

		        T item3 = teamChecker.Item
		          = .
		          = .

		        .Add()
		    endif
            
		    local15 += 1

		    System.Int32 length3 = teamChecker.Length
		endif
        

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()
		physicsData.CollisionWorld = constant44
		return physicsData



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInBox(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, Unity.Mathematics.float3 offset, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, ProjectM.Scripting.HitFilter hitFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		ulong local9 = 0
		System.Single single = offset.z
		  = contextEntity.
		  = single.
		System.Single single2 = offset.z
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInBoxCast = ProjectM.Scripting.Game/Physics.GetEntitiesInBoxCast()
		game.DependenciesInitialized = constant2
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInBox(ProjectM.Scripting.ClientGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, Unity.Mathematics.float3 offset, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, ProjectM.Scripting.HitFilter hitFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		ulong local9 = 0
		System.Single single = offset.z
		  = contextEntity.
		  = single.
		System.Single single2 = offset.z
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInBoxCast = ProjectM.Scripting.Game/Physics.GetEntitiesInBoxCast()
		game.DependenciesInitialized = constant2
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInBox(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, Unity.Mathematics.float3 offset, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInBoxCast = ProjectM.Scripting.Game/Physics.GetEntitiesInBoxCast()
		game.DependenciesInitialized = constant8
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInBox(ProjectM.Scripting.ClientGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, Unity.Mathematics.float3 offset, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInBoxCast = ProjectM.Scripting.Game/Physics.GetEntitiesInBoxCast()
		game.DependenciesInitialized = constant8
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInBoxCast(ProjectM.Scripting.ClientGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 offset, Unity.Mathematics.float3 toPosition, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInBoxCast = ProjectM.Scripting.Game/Physics.GetEntitiesInBoxCast()
		game.DependenciesInitialized = constant9
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInBoxCast(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 offset, Unity.Mathematics.float3 toPosition, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInBoxCast = ProjectM.Scripting.Game/Physics.GetEntitiesInBoxCast()
		game.DependenciesInitialized = constant9
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInBoxCast(ProjectM.Scripting.PhysicsData& physicsData, Unity.Entities.EntityManager entityManager, ProjectM.TeamCheckerMain teamChecker, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 offset, Unity.Mathematics.float3 toPosition, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		ulong local13 = 0

		.Clear()
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = local13.
		  = local13.
		  = local13.
		  = local13.
		  = local13.
		  = local13.
		  = local13.
		  = local13.
		  = local13.
		  = local13.
		  = entityManager.
		  = local13.
		System.Int32 128 = 128

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.BoxCastJob>()

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = teamChecker.Length

		teamChecker..ctor()
		ulong local18 = 0

		System.Int32 length2 = teamChecker.Length

		if (length2 > 0)

		    T item = teamChecker.Item
		      = .
		      = contextEntity.

		    System.Boolean boolean = ProjectM.Scripting.HitFilterUtility.Check()

		    if (boolean != False)

		        if ( == 0)

		            T item2 = teamChecker.Item
		              = .
		              = .
		              = .

		            System.Boolean boolean2 = ProjectM.Scripting.Game/Physics.CheckBlockSpellCollision()

		            if (boolean2 == False)
                        goto INSN_181CEAF58
                    endif
		        endif
                
		        ulong local27 = 0

		        T item3 = teamChecker.Item
		          = .
		          = .

		        teamChecker.Add()
		    endif
            
		    local18 += 1

		    System.Int32 length3 = teamChecker.Length
		endif
        

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()
		physicsData.CollisionWorld = constant45
		return physicsData



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static System.Boolean CheckBlockSpellCollision(ProjectM.Scripting.PhysicsData& physicsData, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity sourceEntity, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 toPosition, System.Boolean debugOneShot)
		System.Single single = fromPosition.z

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> blockSpellCollisionEntities = ProjectM.Scripting.Game/Physics.GetBlockSpellCollisionEntities()

		if (blockSpellCollisionEntities != 0)
		    ulong local13 = 0

		    if (blockSpellCollisionEntities > 0)
		        System.Void* local15 = blockSpellCollisionEntities.m_Buffer

		        [instruction error - managed method being called is null]

		        if (blockSpellCollisionEntities == 0)
		        endif
                
		        return local13
		    endif
            
		    System.Int64 local18 = 1
		    return local18



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInCone(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, Unity.Mathematics.float3 direction, System.Single radius, System.Single angle, ProjectM.Scripting.HitFilter hitFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		ulong local9 = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInCone = ProjectM.Scripting.Game/Physics.GetEntitiesInCone()
		game.DependenciesInitialized = constant7
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInCone(ProjectM.Scripting.ClientGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, Unity.Mathematics.float3 direction, System.Single radius, System.Single angle, ProjectM.Scripting.HitFilter hitFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		ulong local9 = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInCone = ProjectM.Scripting.Game/Physics.GetEntitiesInCone()
		game.DependenciesInitialized = constant7
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInCone(ProjectM.Scripting.ClientGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, Unity.Mathematics.float3 direction, System.Single radius, System.Single angle, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		. = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInCone = ProjectM.Scripting.Game/Physics.GetEntitiesInCone()
		game.DependenciesInitialized = constant8
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInCone(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, Unity.Mathematics.float3 direction, System.Single radius, System.Single angle, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		. = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInCone = ProjectM.Scripting.Game/Physics.GetEntitiesInCone()
		game.DependenciesInitialized = constant8
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInCone(ProjectM.Scripting.PhysicsData& physicsData, Unity.Entities.EntityManager entityManager, ProjectM.TeamCheckerMain teamChecker, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, Unity.Mathematics.float3 direction, System.Single radius, System.Single angle, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		ulong local12 = 0

		.Clear()
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = local12.
		  = local12.
		  = local12.
		  = local12.
		  = local12.
		  = local12.
		  = local12.
		  = local12.
		  = local12.
		  = entityManager.
		System.Int32 128 = 128

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.OverlappingConeJob>()

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = teamChecker.Length

		..ctor()
		ulong local17 = 0

		System.Int32 length2 = .Length

		if (length2 > 0)

		    T item = .Item
		      = .
		      = contextEntity.

		    System.Boolean boolean = ProjectM.Scripting.HitFilterUtility.Check()

		    if (boolean != False)

		        if ( == 0)

		            T item2 = teamChecker.Item
		              = .
		              = .
		              = .

		            System.Boolean boolean2 = ProjectM.Scripting.Game/Physics.CheckBlockSpellCollision()

		            if (boolean2 == False)
                        goto INSN_181CEC3E5
                    endif
		        endif
                
		        ulong local25 = 0

		        T item3 = teamChecker.Item
		          = .
		          = .

		        .Add()
		    endif
            
		    local17 += 1

		    System.Int32 length3 = teamChecker.Length
		endif
        

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit(local12) //(NativeList`1 nativeList)
		physicsData.CollisionWorld = constant43
		return physicsData



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetBlockSpellCollisionEntities(ProjectM.Scripting.PhysicsData& physicsData, Unity.Entities.EntityManager entityManager, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 toPosition, System.Boolean debugOneShot)
		ulong local5 = 0
		ulong local7 = 0

		.Clear()
		  = entityManager.
		local5.m_value = constant12
		System.Int32 2 = 2
		  = entityManager.
		local5. = 
		  = entityManager.
		local5. = constant12
		  = entityManager.
		local5. = 
		  = entityManager.
		local5. = constant12
		  = entityManager.
		local5. = 
		local5. = constant12
		System.Int32 128 = 128
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		System.Single single = toPosition.z
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.RayCastJob>()

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = fromPosition.Length

		..ctor()

		System.Int32 length2 = .Length

		if (length2 > 0)

		    T item = .Item
		      = .

		    T item2 = .Item
		      = .
		      = .

		    .Add()
		    local7 += 1

		    System.Int32 length3 = .Length
		endif
        

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit(local5) //(NativeList`1 nativeList)
		physicsData.CollisionWorld = constant39
		return physicsData



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInRay(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 toPosition, ProjectM.Scripting.HitFilter hitFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		ulong local7 = 0

		.Clear()
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		System.Single single = toPosition.z
		System.Int64 local11 = 2
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.
		  = single.

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.RayCastJob>()
		  = contextEntity.

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = .Length

		..ctor()
		ulong local15 = 0

		System.Int32 length2 = .Length

		if (length2 > 0)

		    T item = .Item
		      = contextEntity.
		      = .
		      = contextEntity.

		    System.Boolean boolean = ProjectM.Scripting.HitFilterUtility.Check()

		    if (boolean != False)

		        if (game == 0)

		            T item2 = .Item
		              = .
		              = .
		              = .

		            System.Boolean boolean2 = ProjectM.Scripting.Game/Physics.CheckBlockSpellCollision()

		            if (boolean2 == False)
                        goto INSN_181CEDB52
                    endif
		        endif
                
		        ulong local24 = 0

		        T item3 = .Item
		          = .
		          = .

		        .Add()
		    endif
            
		    local15 += 1

		    System.Int32 length3 = .Length
		endif
        

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()
		game.DependenciesInitialized = constant44
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> GetEntitiesInRay(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 toPosition, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		ulong local7 = 0

		.Clear()
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = contextEntity.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		System.Single single = toPosition.z
		System.Int64 local9 = 2
		  = single.
		  = single.

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.RayCastJob>()
		  = contextEntity.

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = contextEntity.Length
		System.Int64 local12 = 1
		System.UInt32 local14 = local12 + 1

		..ctor()

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		.CopyFrom()
		game.DependenciesInitialized = local7
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInDonut(ProjectM.Scripting.ClientGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, System.Single radius, System.Single innerRadius, ProjectM.Scripting.HitFilter hitFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		ulong local8 = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInDonut = ProjectM.Scripting.Game/Physics.GetEntitiesInDonut()
		game.DependenciesInitialized = constant6
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInDonut(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, System.Single radius, System.Single innerRadius, ProjectM.Scripting.HitFilter hitFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		ulong local8 = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInDonut = ProjectM.Scripting.Game/Physics.GetEntitiesInDonut()
		game.DependenciesInitialized = constant6
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInDonut(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, System.Single radius, System.Single innerRadius, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		. = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInDonut = ProjectM.Scripting.Game/Physics.GetEntitiesInDonut()
		game.DependenciesInitialized = constant7
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInDonut(ProjectM.Scripting.ClientGameManager& game, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, System.Single radius, System.Single innerRadius, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		  = contextEntity.
		. = 0
		  = contextEntity.
		  = contextEntity.

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInDonut = ProjectM.Scripting.Game/Physics.GetEntitiesInDonut()
		game.DependenciesInitialized = constant7
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> GetEntitiesInDonut(ProjectM.Scripting.PhysicsData& physicsData, Unity.Entities.EntityManager entityManager, ProjectM.TeamCheckerMain teamChecker, Unity.Entities.Entity contextEntity, Unity.Mathematics.float3 position, System.Single radius, System.Single innerRadius, ProjectM.Scripting.HitFilter hitFilter, Unity.Physics.CollisionFilter collisionFilter, System.Boolean ignoreSpellCollisionBlock, System.Boolean debugOneShot)
		ulong local11 = 0

		.Clear()
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = entityManager.
		  = local11.
		  = local11.
		  = local11.
		  = local11.
		  = local11.
		  = local11.
		  = local11.
		  = local11.
		  = local11.
		System.Int32 128 = 128

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.OverlappingDonutCastJob>()

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = teamChecker.Length

		..ctor()
		ulong local16 = 0

		System.Int32 length2 = .Length

		if (length2 > 0)

		    T item = .Item
		      = .
		      = contextEntity.

		    System.Boolean boolean = ProjectM.Scripting.HitFilterUtility.Check()

		    if (boolean != False)

		        if ( == 0)

		            T item2 = teamChecker.Item
		              = .
		              = .
		              = .

		            System.Boolean boolean2 = ProjectM.Scripting.Game/Physics.CheckBlockSpellCollision()

		            if (boolean2 == False)
                        goto INSN_181CECDD5
                    endif
		        endif
                
		        ulong local24 = 0

		        T item3 = teamChecker.Item
		          = .
		          = .

		        .Add()
		    endif
            
		    local16 += 1

		    System.Int32 length3 = teamChecker.Length
		endif
        

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()
		physicsData.CollisionWorld = constant45
		return physicsData



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> GetEntitiesInSphereWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 position, System.Single radius, System.Boolean debugOneShot, System.Boolean ignoreSpellCollisionBlock)
		ulong local5 = 0

		Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> entitiesInSphereCastWithoutFilter = ProjectM.Scripting.Game/Physics.GetEntitiesInSphereCastWithoutFilter()
		game.DependenciesInitialized = constant3
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> GetEntitiesInSphereWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 position, System.Single radius, Unity.Physics.CollisionFilter collisionFilter, System.Boolean debugOneShot, System.Boolean ignoreSpellCollisionBlock)
		. = 0

		Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> entitiesInSphereCastWithoutFilter = ProjectM.Scripting.Game/Physics.GetEntitiesInSphereCastWithoutFilter()
		game.DependenciesInitialized = constant4
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> GetEntitiesInSphereCastWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 toPosition, System.Single radius, System.Boolean debugOneShot, System.Boolean ignoreSpellCollisionBlock)
		ulong local6 = 0
		System.Single single = toPosition.z

		Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> entitiesInSphereCastWithoutFilter = ProjectM.Scripting.Game/Physics.GetEntitiesInSphereCastWithoutFilter()
		game.DependenciesInitialized = constant4
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> GetEntitiesInSphereCastWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 toPosition, System.Single radius, Unity.Physics.CollisionFilter collisionFilter, System.Boolean debugOneShot, System.Boolean ignoreSpellCollisionBlock)
		ulong local7 = 0

		.Clear()
		System.Single single = fromPosition.z
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		System.Single single2 = toPosition.z
		  = single2.
		  = fromPosition.
		single2. = single
		single2. = constant14
		single2. = single
		single2. = constant14
		single2. = single
		single2. = constant14
		single2. = single
		single2. = constant14
		single2.m_value = single
		single2. = constant14
		single2. = single

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.SphereCastJob>()
		  = fromPosition.

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = .Length

		..ctor()

		System.Int32 length2 = .Length

		T item = .Item
		  = .
		  = .

		if (game == 0)
		      = fromPosition.
		    System.Single single3 = toPosition.z

		    System.Boolean boolean = ProjectM.Scripting.Game/Physics.CheckBlockSpellCollision()

		    if (boolean == False)
                goto INSN_181CEE2BB
            endif
		endif
        

		.Add()

		INSN_181CEE2BB:

		System.Int32 length3 = .Length
		System.Int64 local21 = 1
		System.UInt32 local23 = local21 + 1

		..ctor()

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit(local7) //(NativeList`1 nativeList)

		.CopyFrom()
		game.DependenciesInitialized = local7
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> GetEntitiesInBoxWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, System.Boolean debugOneShot)
		ulong local5 = 0
		  = rotation.

		Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> entitiesInBoxCastWithoutFilter = ProjectM.Scripting.Game/Physics.GetEntitiesInBoxCastWithoutFilter()
		game.DependenciesInitialized = constant4
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> GetEntitiesInBoxWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, Unity.Physics.CollisionFilter collisionFilter, System.Boolean debugOneShot)
		. = 0
		  = rotation.

		Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> entitiesInBoxCastWithoutFilter = ProjectM.Scripting.Game/Physics.GetEntitiesInBoxCastWithoutFilter()
		game.DependenciesInitialized = constant5
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> GetEntitiesInBoxCastWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 toPosition, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, System.Boolean debugOneShot)
		ulong local6 = 0
		  = rotation.

		Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> entitiesInBoxCastWithoutFilter = ProjectM.Scripting.Game/Physics.GetEntitiesInBoxCastWithoutFilter()
		game.DependenciesInitialized = constant4
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> GetEntitiesInBoxCastWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 toPosition, Unity.Mathematics.quaternion rotation, Unity.Mathematics.float3 size, Unity.Physics.CollisionFilter collisionFilter, System.Boolean debugOneShot)
		ulong local7 = 0

		.Clear()
		System.Single single = fromPosition.z
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		System.Single single2 = toPosition.z
		System.Int64 local10 = 2
		  = rotation.
		  = single2.
		  = single2.
		  = fromPosition.

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.BoxCastJob>()
		  = fromPosition.

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = fromPosition.Length
		System.Int64 local13 = 1
		System.UInt32 local15 = local13 + 1

		..ctor()

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		.CopyFrom()
		game.DependenciesInitialized = local7
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> GetEntitiesInConeWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 position, Unity.Mathematics.float3 direction, System.Single radius, System.Single angle, System.Boolean debugOneShot)
		ulong local8 = 0

		.Clear()
		System.Single single = position.z
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.
		  = local8.
		  = local8.
		  = local8.
		  = local8.
		  = local8.
		  = local8.
		System.Single single2 = direction.z
		  = position.
		single2. = single
		single2. = constant12
		single2. = single
		single2. = constant12
		single2. = single
		single2. = constant12
		single2. = single
		single2. = constant12
		single2.m_value = single
		single2. = constant12
		single2. = single

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.OverlappingConeJob>()
		  = position.

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = position.Length
		System.Int64 local14 = 1
		System.UInt32 local16 = local14 + 1

		..ctor()

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		.CopyFrom()
		game.DependenciesInitialized = local8
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> GetEntitiesInConeWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 position, Unity.Mathematics.float3 direction, System.Single radius, System.Single angle, Unity.Physics.CollisionFilter collisionFilter, System.Boolean debugOneShot)
		ulong local7 = 0

		.Clear()
		System.Single single = position.z
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		System.Single single2 = direction.z
		  = single2.
		  = position.
		single2. = single
		single2. = constant12
		single2. = single
		single2. = constant12
		single2. = single
		single2. = constant12
		single2. = single
		single2. = constant12
		single2.m_value = single
		single2. = constant12
		single2. = single

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.OverlappingConeJob>()
		  = position.

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = position.Length
		System.Int64 local13 = 1
		System.UInt32 local15 = local13 + 1

		..ctor()

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		.CopyFrom()
		game.DependenciesInitialized = local7
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> GetEntitiesInRayWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 toPosition, System.Boolean debugOneShot)
		ulong local6 = 0

		.Clear()
		System.Single single = fromPosition.z
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = local6.
		  = local6.
		  = local6.
		  = local6.
		  = local6.
		  = local6.
		System.Int64 local9 = 2
		  = debugOneShot.

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.RayCastJob>()
		  = fromPosition.

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = fromPosition.Length
		System.Int64 local12 = 1
		System.UInt32 local14 = local12 + 1

		..ctor()

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		.CopyFrom()
		game.DependenciesInitialized = local6
		return game



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/Physics
	static Unity.Collections.NativeArray`1<Unity.Physics.RaycastHit> GetEntitiesInRayWithoutFilter(ProjectM.Scripting.ServerGameManager& game, Unity.Mathematics.float3 fromPosition, Unity.Mathematics.float3 toPosition, Unity.Physics.CollisionFilter collisionFilter, System.Boolean debugOneShot)
		ulong local5 = 0

		.Clear()
		System.Single single = fromPosition.z
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = fromPosition.
		  = local5.
		  = local5.
		  = local5.
		  = local5.
		  = local5.
		  = local5.
		System.Int64 local8 = 2
		System.Int32 groupIndex = collisionFilter.GroupIndex
		  = groupIndex.

		Unity.Jobs.IJobExtensions.Run<ProjectM.Scripting.RayCastJob>()
		  = fromPosition.

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		System.Int32 length = fromPosition.Length
		System.Int64 local12 = 1
		System.UInt32 local14 = local12 + 1

		..ctor()

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		.CopyFrom()
		game.DependenciesInitialized = local5
		return game


