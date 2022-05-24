Type: GameManager_Shared


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean TryGetBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<T>& buffer)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		      = boolean.

		    [instruction error - managed method being called is null]
		    buffer.m_Buffer = constant5
		    return True
		endif
        
		ulong local4 = 0
		buffer.m_Buffer = local4
		buffer. = local4
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static Unity.Entities.DynamicBuffer`1<T> GetBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)
		      = boolean.

		    [instruction error - managed method being called is null]
		    entityManager.m_EntityDataAccess = constant14
		    return entityManager
		endif
        

		System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()
		System.Object[] local5 = new System.Object[6]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local5 == 0)
            goto INSN_1829918D2
        endif

		if (local5 == 0)
            goto INSN_182991B21
        endif

		INSN_1829918D2:
		local5[0] = local5
		  = .

		if (GameManager_Shared == 0)
            goto INSN_182991937
        endif

		if (GameManager_Shared == 0)
            goto INSN_182991B41
        endif

		INSN_182991937:
		local5[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_182991996
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_182991B61
        endif

		INSN_182991996:
		local5[2] = currentlyExecutingPefabGUID
		  = currentlyExecutingPefabGUID.

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		if (typeFromHandle == 0)
            goto INSN_1829919FF
        endif

		if (typeFromHandle == 0)
            goto INSN_182991B81
        endif

		INSN_1829919FF:
		local5[3] = typeFromHandle

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		if (debugName == 0)
            goto INSN_182991A48
        endif

		if (debugName == 0)
            goto INSN_182991BA1
        endif

		INSN_182991A48:
		local5[4] = debugName

		if (local13 == 0)
            goto INSN_182991A9A
        endif

		if (local13 == 0)
            goto INSN_182991BC1
        endif

		INSN_182991A9A:
		local5[5] = local13

		System.String string = System.String.Format("{0}:{1} {2} Trying to get missing Buffer of type: {3} on entity: {4} ({5})!", local5) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local17 = 0
		entityManager.m_EntityDataAccess = local17
		return entityManager
		throw new System.NullReferenceException()

		INSN_182991B21:

		INSN_182991B41:

		INSN_182991B61:

		INSN_182991B81:

		INSN_182991BA1:

		INSN_182991BC1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static T GetComponent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)
		      = boolean.

		    [instruction error - managed method being called is null]
		      = boolean.
		    entityManager.m_EntityDataAccess = constant14
		      = boolean.
		    entityManager. = 
		      = boolean.
		    entityManager. = constant14
		      = boolean.
		    entityManager. = 
		      = boolean.
		    entityManager. = constant14
		      = boolean.
		    entityManager. = 
		      = boolean.
		    entityManager. = constant14
		      = boolean.
		    entityManager. = constant14
		      = boolean.
		      = boolean.
		    entityManager. = 
		    entityManager. = constant14
		    entityManager. = boolean
		    return entityManager
		endif
        

		System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()
		System.Object[] local5 = new System.Object[6]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local5 == 0)
            goto INSN_18393D60C
        endif

		if (local5 == 0)
            goto INSN_18393D8DE
        endif

		INSN_18393D60C:
		local5[0] = local5
		  = .

		if (GameManager_Shared == 0)
            goto INSN_18393D671
        endif

		if (GameManager_Shared == 0)
            goto INSN_18393D8FE
        endif

		INSN_18393D671:
		local5[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_18393D6D0
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_18393D91E
        endif

		INSN_18393D6D0:
		local5[2] = currentlyExecutingPefabGUID
		  = currentlyExecutingPefabGUID.

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		if (typeFromHandle == 0)
            goto INSN_18393D739
        endif

		if (typeFromHandle == 0)
            goto INSN_18393D93E
        endif

		INSN_18393D739:
		local5[3] = typeFromHandle

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		if (debugName == 0)
            goto INSN_18393D785
        endif

		if (debugName == 0)
            goto INSN_18393D95E
        endif

		INSN_18393D785:
		local5[4] = debugName

		if (local13 == 0)
            goto INSN_18393D7DA
        endif

		if (local13 == 0)
            goto INSN_18393D97E
        endif

		INSN_18393D7DA:
		local5[5] = local13

		System.String string = System.String.Format("{0}:{1} {2} Trying to get missing Component of type: {3} on entity: {4} ({5})!", local5) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		entityManager.m_EntityDataAccess = 
		entityManager. = 
		entityManager. = 
		entityManager. = 
		entityManager. = 
		entityManager. = 
		entityManager. = 
		entityManager. = 
		entityManager. = 
		entityManager. = 
		entityManager. = 0
		return entityManager
		throw new System.NullReferenceException()

		INSN_18393D8DE:

		INSN_18393D8FE:

		INSN_18393D91E:

		INSN_18393D93E:

		INSN_18393D95E:

		INSN_18393D97E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.ValueTuple`2<T1,T2> GetComponents(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		[instruction error - managed method being called is null]
		System.Int64 local5 = 2
		entityManager. = local4
		entityManager. = constant4
		entityManager. = local4
		entityManager. = constant4
		entityManager. = local4
		entityManager. = constant4
		entityManager. = local4
		entityManager. = constant4
		entityManager.m_EntityDataAccess = local5
		return entityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.ValueTuple`3<T1,T2,T3> GetComponents(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		[instruction error - managed method being called is null]
		entityManager.m_EntityDataAccess = local3
		entityManager. = 
		entityManager. = local3
		entityManager. = 
		entityManager. = local3
		entityManager. = 
		entityManager. = local3
		entityManager. = 
		return entityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean HasComponent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Void SetComponentImmediate(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, T component)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    [instruction error - managed method being called is null]
		    return
		endif
        

		System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()
		System.Object[] local6 = new System.Object[5]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local6 == 0)
            goto INSN_18350D223
        endif

		if (local6 == 0)
            goto INSN_18350D3E9
        endif

		INSN_18350D223:
		local6[0] = local6
		  = .

		if (GameManager_Shared == 0)
            goto INSN_18350D282
        endif

		if (GameManager_Shared == 0)
            goto INSN_18350D409
        endif

		INSN_18350D282:
		local6[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_18350D2E1
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_18350D429
        endif

		INSN_18350D2E1:
		local6[2] = currentlyExecutingPefabGUID

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		if (debugName == 0)
            goto INSN_18350D32D
        endif

		if (debugName == 0)
            goto INSN_18350D449
        endif

		INSN_18350D32D:
		local6[3] = debugName

		if (local12 == 0)
            goto INSN_18350D382
        endif

		if (local12 == 0)
            goto INSN_18350D469
        endif

		INSN_18350D382:
		local6[4] = local12

		System.String string = System.String.Format("{0}:{1} {2} Trying to set missing Component of type:  on entity: {3} ({4})!", local6) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_18350D3E9:

		INSN_18350D409:

		INSN_18350D429:

		INSN_18350D449:

		INSN_18350D469:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Void SetComponentDeferred(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity entity, T component)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean TryGetComponent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, T& component)

		System.Boolean boolean = entityManager.HasComponent(entity) //(Entity entity)

		if (boolean != False)
		      = boolean.

		    [instruction error - managed method being called is null]
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		      = boolean.
		    component. = constant5
		    component. = 
		    component. = constant5
		    component. = 
		    component. = constant5
		    component. = 
		    component. = constant5
		    component. = 
		    component. = constant5
		    component. = 
		    component. = 0
		else
		    ulong local5 = 0
		endif
        
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean TryGetComponents(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, T1& component1, T2& component2)

		if ( != 0)

		    if ( != 0)
		    else
		        ulong local4 = 0
		        component1. = local4
		        component1. = local4
		        component1. = local4
		        component1. = local4
		        component1. = local4
		        component2. = local4
		        component2. = local4
		    endif
            
		    return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean HasSingleton(Unity.Entities.EntityManager entityManager)
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[0]
		local4[0] = local4

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		System.Int32 int32 = .CalculateEntityCount()
		System.Boolean local10 = int32 == 1

		.Dispose()

		if (constant12 == 0)
		    return local10
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static T GetSingleton(Unity.Entities.EntityManager entityManager)
		ulong local3 = 0
		ulong local4 = 0

		if (local3 != 0)
		    System.Int32 1 = 1
		    Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[0]
		    local5[0] = local5

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		      = entityQuery.

		    [instruction error - managed method being called is null]

		    .Dispose()

		    if (constant26 != 0)
                goto INSN_18350C595
            endif
		else
		    System.Object[] local10 = new System.Object[4]
		    Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		    if (local10 != 0)

		        if (local10 == 0)
                    goto INSN_18350C5A6
                endif
		    endif
            
		    local10[0] = local10
		      = .

		    if (GameManager_Shared == 0)
                goto INSN_18350C438
            endif

		    if (GameManager_Shared == 0)
                goto INSN_18350C5C6
            endif

		    INSN_18350C438:
		    local10[1] = GameManager_Shared
		    ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		    if (currentlyExecutingPefabGUID == 0)
                goto INSN_18350C49D
            endif

		    if (currentlyExecutingPefabGUID == 0)
                goto INSN_18350C5E6
            endif

		    INSN_18350C49D:
		    local10[2] = currentlyExecutingPefabGUID
		      = currentlyExecutingPefabGUID.

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    if (typeFromHandle == 0)
                goto INSN_18350C506
            endif

		    if (typeFromHandle == 0)
                goto INSN_18350C606
            endif

		    INSN_18350C506:
		    local10[3] = typeFromHandle

		    System.String string = System.String.Format("{0}:{1} {2} Trying to get missing singleton of type: {3}!", local10) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return entityManager
		throw new System.NullReferenceException()

		INSN_18350C595:

		INSN_18350C5A6:

		INSN_18350C5C6:

		INSN_18350C5E6:

		INSN_18350C606:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static Unity.Entities.Entity GetSingletonEntity(Unity.Entities.EntityManager entityManager)
		ulong local2 = 0
		ulong local3 = 0

		if (local3 != 0)
		    System.Int32 1 = 1
		    Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[0]
		    local4[0] = local4

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_18350BD52
            endif
		    return singletonEntity
		endif
        
		System.Object[] local11 = new System.Object[4]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local11 == 0)
            goto INSN_18350BBA9
        endif

		if (local11 == 0)
            goto INSN_18350BD63
        endif

		INSN_18350BBA9:
		local11[0] = local11
		  = .

		if (GameManager_Shared == 0)
            goto INSN_18350BC0D
        endif

		if (GameManager_Shared == 0)
            goto INSN_18350BD83
        endif

		INSN_18350BC0D:
		local11[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_18350BC72
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_18350BDA3
        endif

		INSN_18350BC72:
		local11[2] = currentlyExecutingPefabGUID
		  = currentlyExecutingPefabGUID.

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		if (typeFromHandle == 0)
            goto INSN_18350BCDA
        endif

		if (typeFromHandle == 0)
            goto INSN_18350BDC3
        endif

		INSN_18350BCDA:
		local11[3] = typeFromHandle

		System.String string = System.String.Format("{0}:{1} {2} Trying to get missing singleton of type: {3}!", local11) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		return local2
		throw new System.NullReferenceException()

		INSN_18350BD52:

		INSN_18350BD63:

		INSN_18350BD83:

		INSN_18350BDA3:

		INSN_18350BDC3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean TryGetSingletonEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity& entity)

		if ( != 0)
		    entity.Index = 
		    return True
		endif
        
		ulong local2 = 0
		entity.Index = local2
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean HasBuff(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.ComponentModel.IContainer container = entityManager.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean HasBuff(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.PrefabGUID buffPrefabGuid)

		System.Boolean boolean = ProjectM.BuffUtility.HasBuff(entityManager, entity, buffPrefabGuid) //(EntityManager entityManager, Entity entity, PrefabGUID buffPrefabGuid)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean TryGetBuff(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.PrefabGUID entityGUID, Unity.Entities.Entity& buff)

		System.Boolean boolean = ProjectM.BuffUtility.TryGetBuff(entityManager, entity, entityGUID, buff) //(EntityManager entityManager, Entity entity, PrefabGUID buffPrefabGuid, Entity& buff)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Void Destroy(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager, entity, local3) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.String GetDebugName(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, entity) //(EntityManager entityManager, Entity entity)
		return debugName



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static Unity.Entities.Entity InstantiateEntityImmediate(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabGuidMap, Unity.Entities.Entity creator, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local4 = prefabGuid.GuidHash

		System.Boolean boolean = prefabGuidMap.TryGetValue()

		if (boolean != False)

		    Unity.Entities.Entity entity = ProjectM.Scripting.GameManager_Shared.InstantiateEntityImmediate()
		    return entity
		endif
        
		System.Object[] local9 = new System.Object[4]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local9 == 0)
            goto INSN_1829E1D35
        endif

		if (local9 == 0)
            goto INSN_1829E1EA9
        endif

		INSN_1829E1D35:
		local9[0] = local9
		  = .

		if (GameManager_Shared == 0)
            goto INSN_1829E1D94
        endif

		if (GameManager_Shared == 0)
            goto INSN_1829E1EC9
        endif

		INSN_1829E1D94:
		local9[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E1DF3
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E1EE9
        endif

		INSN_1829E1DF3:
		local9[2] = currentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E1E41
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E1F09
        endif

		INSN_1829E1E41:
		local9[3] = currentlyExecutingPefabGUID

		System.String string = System.String.Format("{0}:{1} {2} Entity prefab was not found! Hash: {3}", local9) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local16 = 0

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		INSN_1829E1EA9:

		INSN_1829E1EC9:

		INSN_1829E1EE9:

		INSN_1829E1F09:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static Unity.Entities.Entity InstantiateEntityImmediate(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity creator, Unity.Entities.Entity prefab)

		Unity.Entities.Entity entity = .Instantiate(prefab) //(Entity srcEntity)

		System.Boolean boolean = .HasComponent<ProjectM.EntityOwner>(prefab) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.Entity ownerOrSelf = ProjectM.Scripting.GameManager_Shared.GetOwnerOrSelf()

		    .SetComponentData<ProjectM.EntityOwner>()
		endif
        

		System.Boolean boolean2 = .HasComponent<ProjectM.EntityCreator>(prefab) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1829E20B4
        endif
		ulong local10 = 0

		[instruction error - managed method being called is null]
		  = boolean2.

		.SetComponentData<ProjectM.EntityCreator>(entity, local10) //(Entity entity, T componentData)

		INSN_1829E20B4:

		System.Boolean boolean3 = .HasComponent<ProjectM.Team>(prefab) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1829E2115
        endif

		System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>()

		if (boolean4 == False)
            goto INSN_1829E2115
        endif

		.SetComponentData<ProjectM.Team>()

		INSN_1829E2115:

		System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityOwner>()

		if (boolean5 == False)
            goto INSN_1829E2159
        endif

		System.Boolean boolean6 = .AddComponentData<ProjectM.AbilityOwner>()

		INSN_1829E2159:

		ProjectM.SpawnUtility.DisableSpawned()
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static Unity.Entities.Entity InstantiateEntityDeferred(Unity.Entities.EntityManager entityManager, EntityCommandBufferSafe commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabGuidMap, Unity.Entities.Entity owner, ProjectM.PrefabGUID prefabGuid)

		System.Boolean boolean = prefabGuidMap.TryGetValue()

		if (boolean != False)

		    Unity.Entities.Entity entity = .Instantiate()

		    System.Boolean boolean2 = .HasComponent<ProjectM.EntityOwner>()

		    if (boolean2 != False)

		        Unity.Entities.Entity ownerOrSelf = ProjectM.Scripting.GameManager_Shared.GetOwnerOrSelf()

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		    endif
            

		    System.Boolean boolean3 = .HasComponent<ProjectM.EntityCreator>()

		    if (boolean3 == False)
                goto INSN_1829E1814
            endif

		    [instruction error - managed method being called is null]
		      = boolean3.

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_1829E1814:
		    return entity
		endif
        
		System.Object[] local15 = new System.Object[4]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local15 == 0)
            goto INSN_1829E1891
        endif

		if (local15 == 0)
            goto INSN_1829E19FF
        endif

		INSN_1829E1891:
		local15[0] = local15
		  = .

		if (GameManager_Shared == 0)
            goto INSN_1829E18EE
        endif

		if (GameManager_Shared == 0)
            goto INSN_1829E1A1F
        endif

		INSN_1829E18EE:
		local15[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E194B
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E1A3F
        endif

		INSN_1829E194B:
		local15[2] = currentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E1997
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E1A5F
        endif

		INSN_1829E1997:
		local15[3] = currentlyExecutingPefabGUID

		System.String string = System.String.Format("{0}:{1} {2} Entity prefab was not found! Hash: {3}", local15) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local21 = 0

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		INSN_1829E19FF:

		INSN_1829E1A1F:

		INSN_1829E1A3F:

		INSN_1829E1A5F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static Unity.Entities.Entity InstantiateEntityDeferred(Unity.Entities.EntityManager entityManager, EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity creator, Unity.Entities.Entity prefab)

		Unity.Entities.Entity entity = commandBuffer.Instantiate(prefab) //(Entity e)

		System.Boolean boolean = .HasComponent<ProjectM.EntityOwner>(prefab) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.Entity ownerOrSelf = ProjectM.Scripting.GameManager_Shared.GetOwnerOrSelf()

		    commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		endif
        

		System.Boolean boolean2 = .HasComponent<ProjectM.EntityCreator>(prefab) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1829E1BEB
        endif

		[instruction error - managed method being called is null]
		  = boolean2.

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_1829E1BEB:
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static Unity.Entities.Entity GetPrefabEntity(Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabGuidMap, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local2 = prefabGuid.GuidHash

		System.Boolean boolean = prefabGuidMap.TryGetValue()

		if (boolean != False)
		    return local3
		endif
        
		System.Object[] local5 = new System.Object[4]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local5 == 0)
            goto INSN_1829E1391
        endif

		if (local5 == 0)
            goto INSN_1829E1510
        endif

		INSN_1829E1391:
		local5[0] = local5
		  = .

		if (GameManager_Shared == 0)
            goto INSN_1829E13F0
        endif

		if (GameManager_Shared == 0)
            goto INSN_1829E1530
        endif

		INSN_1829E13F0:
		local5[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E144F
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E1550
        endif

		INSN_1829E144F:
		local5[2] = currentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E149D
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_1829E1570
        endif

		INSN_1829E149D:
		local5[3] = currentlyExecutingPefabGUID

		System.String string = System.String.Format("{0}:{1} {2} Entity prefab was not found! Hash: {3}", local5) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local12 = 0

		[instruction error - managed method being called is null]
		return string
		throw new System.NullReferenceException()

		INSN_1829E1510:

		INSN_1829E1530:

		INSN_1829E1550:

		INSN_1829E1570:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static Unity.Entities.Entity GetOwnerOrSelf(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.EntityOwner>(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.EntityOwner componentData = .GetComponentData<ProjectM.EntityOwner>(entity) //(Entity entity)

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)

		        ProjectM.EntityOwner componentData2 = .GetComponentData<ProjectM.EntityOwner>(entity) //(Entity entity)
		        return componentData2
		    endif
            
		    return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static Unity.Entities.Entity GetOwner(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		ProjectM.EntityOwner component = ProjectM.Scripting.GameManager_Shared.GetComponent<ProjectM.EntityOwner>(entityManager, entity) //(EntityManager entityManager, Entity entity)
		return component



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean HasOwner(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.EntityOwner>(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.EntityOwner componentData = .GetComponentData<ProjectM.EntityOwner>(entity) //(Entity entity)

		    System.Boolean boolean2 = .Exists()
		    return boolean2
		endif
        
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static System.Boolean TryGetOwner(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Entities.Entity& result)

		System.Boolean boolean = .HasComponent<ProjectM.EntityOwner>(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.EntityOwner componentData = .GetComponentData<ProjectM.EntityOwner>(entity) //(Entity entity)

		    System.Boolean boolean2 = .Exists()

		    if (boolean2 != False)

		        ProjectM.EntityOwner componentData2 = .GetComponentData<ProjectM.EntityOwner>(entity) //(Entity entity)
		        result.Index = componentData2
		        return True
		    endif
            
		    ulong local9 = 0
		    result.Index = local9
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameManager_Shared
	static ProjectM.EntityInput GetInput(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		ProjectM.EntityInput component = ProjectM.Scripting.GameManager_Shared.GetComponent<ProjectM.EntityInput>()
		System.Single single = component.AimPosition.z
		entityManager.m_EntityDataAccess = constant7
		Unity.Mathematics.float3 aimDirection = component.AimDirection
		entityManager. = single
		Unity.Mathematics.float3 aimPositionPlane = component.AimPositionPlane
		entityManager. = aimDirection
		System.Int32 version = component.HoveredEntity.Version
		entityManager. = aimPositionPlane
		ProjectM.InputState state = component.State
		entityManager. = version
		ProjectM.InputFlag inputsDown = component.State.InputsDown
		entityManager. = state
		entityManager. = inputsDown
		return entityManager


