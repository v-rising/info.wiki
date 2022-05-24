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

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .HasComponent()

		if (boolean == False)
            goto INSN_181A4C077
        endif
		  = boolean.

		[instruction error - managed method being called is null]
		entityManager.m_EntityDataAccess = constant14
		return entityManager

		INSN_181A4C077:

		System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()
		System.Object[] local5 = new System.Object[6]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local5 == 0)
            goto INSN_181A4C102
        endif

		if (local5 == 0)
            goto INSN_181A4C351
        endif

		INSN_181A4C102:
		local5[0] = local5
		  = .

		if (GameManager_Shared == 0)
            goto INSN_181A4C167
        endif

		if (GameManager_Shared == 0)
            goto INSN_181A4C371
        endif

		INSN_181A4C167:
		local5[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_181A4C1C6
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_181A4C391
        endif

		INSN_181A4C1C6:
		local5[2] = currentlyExecutingPefabGUID
		  = currentlyExecutingPefabGUID.

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		if (typeFromHandle == 0)
            goto INSN_181A4C22F
        endif

		if (typeFromHandle == 0)
            goto INSN_181A4C3B1
        endif

		INSN_181A4C22F:
		local5[3] = typeFromHandle

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		if (debugName == 0)
            goto INSN_181A4C278
        endif

		if (debugName == 0)
            goto INSN_181A4C3D1
        endif

		INSN_181A4C278:
		local5[4] = debugName

		if (local13 == 0)
            goto INSN_181A4C2CA
        endif

		if (local13 == 0)
            goto INSN_181A4C3F1
        endif

		INSN_181A4C2CA:
		local5[5] = local13

		System.String string = System.String.Format("{0}:{1} {2} Trying to get missing Buffer of type: {3} on entity: {4} ({5})!", local5) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local17 = 0
		entityManager.m_EntityDataAccess = local17
		return entityManager
		throw new System.NullReferenceException()

		INSN_181A4C351:

		INSN_181A4C371:

		INSN_181A4C391:

		INSN_181A4C3B1:

		INSN_181A4C3D1:

		INSN_181A4C3F1:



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
            goto INSN_181A546AC
        endif

		if (local5 == 0)
            goto INSN_181A5497E
        endif

		INSN_181A546AC:
		local5[0] = local5
		  = .

		if (GameManager_Shared == 0)
            goto INSN_181A54711
        endif

		if (GameManager_Shared == 0)
            goto INSN_181A5499E
        endif

		INSN_181A54711:
		local5[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_181A54770
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_181A549BE
        endif

		INSN_181A54770:
		local5[2] = currentlyExecutingPefabGUID
		  = currentlyExecutingPefabGUID.

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		if (typeFromHandle == 0)
            goto INSN_181A547D9
        endif

		if (typeFromHandle == 0)
            goto INSN_181A549DE
        endif

		INSN_181A547D9:
		local5[3] = typeFromHandle

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		if (debugName == 0)
            goto INSN_181A54825
        endif

		if (debugName == 0)
            goto INSN_181A549FE
        endif

		INSN_181A54825:
		local5[4] = debugName

		if (local13 == 0)
            goto INSN_181A5487A
        endif

		if (local13 == 0)
            goto INSN_181A54A1E
        endif

		INSN_181A5487A:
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

		INSN_181A5497E:

		INSN_181A5499E:

		INSN_181A549BE:

		INSN_181A549DE:

		INSN_181A549FE:

		INSN_181A54A1E:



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
            goto INSN_181AB1DF3
        endif

		if (local6 == 0)
            goto INSN_181AB1FB9
        endif

		INSN_181AB1DF3:
		local6[0] = local6
		  = .

		if (GameManager_Shared == 0)
            goto INSN_181AB1E52
        endif

		if (GameManager_Shared == 0)
            goto INSN_181AB1FD9
        endif

		INSN_181AB1E52:
		local6[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_181AB1EB1
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_181AB1FF9
        endif

		INSN_181AB1EB1:
		local6[2] = currentlyExecutingPefabGUID

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		if (debugName == 0)
            goto INSN_181AB1EFD
        endif

		if (debugName == 0)
            goto INSN_181AB2019
        endif

		INSN_181AB1EFD:
		local6[3] = debugName

		if (local12 == 0)
            goto INSN_181AB1F52
        endif

		if (local12 == 0)
            goto INSN_181AB2039
        endif

		INSN_181AB1F52:
		local6[4] = local12

		System.String string = System.String.Format("{0}:{1} {2} Trying to set missing Component of type:  on entity: {3} ({4})!", local6) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_181AB1FB9:

		INSN_181AB1FD9:

		INSN_181AB1FF9:

		INSN_181AB2019:

		INSN_181AB2039:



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
                goto INSN_181AB1165
            endif
		else
		    System.Object[] local10 = new System.Object[4]
		    Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		    if (local10 != 0)

		        if (local10 == 0)
                    goto INSN_181AB1176
                endif
		    endif
            
		    local10[0] = local10
		      = .

		    if (GameManager_Shared == 0)
                goto INSN_181AB1008
            endif

		    if (GameManager_Shared == 0)
                goto INSN_181AB1196
            endif

		    INSN_181AB1008:
		    local10[1] = GameManager_Shared
		    ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		    if (currentlyExecutingPefabGUID == 0)
                goto INSN_181AB106D
            endif

		    if (currentlyExecutingPefabGUID == 0)
                goto INSN_181AB11B6
            endif

		    INSN_181AB106D:
		    local10[2] = currentlyExecutingPefabGUID
		      = currentlyExecutingPefabGUID.

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    if (typeFromHandle == 0)
                goto INSN_181AB10D6
            endif

		    if (typeFromHandle == 0)
                goto INSN_181AB11D6
            endif

		    INSN_181AB10D6:
		    local10[3] = typeFromHandle

		    System.String string = System.String.Format("{0}:{1} {2} Trying to get missing singleton of type: {3}!", local10) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return entityManager
		throw new System.NullReferenceException()

		INSN_181AB1165:

		INSN_181AB1176:

		INSN_181AB1196:

		INSN_181AB11B6:

		INSN_181AB11D6:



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
                goto INSN_181AB0922
            endif
		    return singletonEntity
		endif
        
		System.Object[] local11 = new System.Object[4]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local11 == 0)
            goto INSN_181AB0779
        endif

		if (local11 == 0)
            goto INSN_181AB0933
        endif

		INSN_181AB0779:
		local11[0] = local11
		  = .

		if (GameManager_Shared == 0)
            goto INSN_181AB07DD
        endif

		if (GameManager_Shared == 0)
            goto INSN_181AB0953
        endif

		INSN_181AB07DD:
		local11[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_181AB0842
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_181AB0973
        endif

		INSN_181AB0842:
		local11[2] = currentlyExecutingPefabGUID
		  = currentlyExecutingPefabGUID.

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		if (typeFromHandle == 0)
            goto INSN_181AB08AA
        endif

		if (typeFromHandle == 0)
            goto INSN_181AB0993
        endif

		INSN_181AB08AA:
		local11[3] = typeFromHandle

		System.String string = System.String.Format("{0}:{1} {2} Trying to get missing singleton of type: {3}!", local11) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		return local2
		throw new System.NullReferenceException()

		INSN_181AB0922:

		INSN_181AB0933:

		INSN_181AB0953:

		INSN_181AB0973:

		INSN_181AB0993:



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
            goto INSN_184B24295
        endif

		if (local9 == 0)
            goto INSN_184B24409
        endif

		INSN_184B24295:
		local9[0] = local9
		  = .

		if (GameManager_Shared == 0)
            goto INSN_184B242F4
        endif

		if (GameManager_Shared == 0)
            goto INSN_184B24429
        endif

		INSN_184B242F4:
		local9[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B24353
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B24449
        endif

		INSN_184B24353:
		local9[2] = currentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B243A1
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B24469
        endif

		INSN_184B243A1:
		local9[3] = currentlyExecutingPefabGUID

		System.String string = System.String.Format("{0}:{1} {2} Entity prefab was not found! Hash: {3}", local9) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local16 = 0

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		INSN_184B24409:

		INSN_184B24429:

		INSN_184B24449:

		INSN_184B24469:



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
            goto INSN_184B24614
        endif
		ulong local10 = 0

		[instruction error - managed method being called is null]
		  = boolean2.

		.SetComponentData<ProjectM.EntityCreator>(entity, local10) //(Entity entity, T componentData)

		INSN_184B24614:

		System.Boolean boolean3 = .HasComponent<ProjectM.Team>(prefab) //(Entity entity)

		if (boolean3 == False)
            goto INSN_184B24675
        endif

		System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>()

		if (boolean4 == False)
            goto INSN_184B24675
        endif

		.SetComponentData<ProjectM.Team>()

		INSN_184B24675:

		System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityOwner>()

		if (boolean5 == False)
            goto INSN_184B246B9
        endif

		System.Boolean boolean6 = .AddComponentData<ProjectM.AbilityOwner>()

		INSN_184B246B9:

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
                goto INSN_184B23D74
            endif

		    [instruction error - managed method being called is null]
		      = boolean3.

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_184B23D74:
		    return entity
		endif
        
		System.Object[] local15 = new System.Object[4]
		Unity.Entities.Entity currentlyExecutingEntity = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingEntity

		if (local15 == 0)
            goto INSN_184B23DF1
        endif

		if (local15 == 0)
            goto INSN_184B23F5F
        endif

		INSN_184B23DF1:
		local15[0] = local15
		  = .

		if (GameManager_Shared == 0)
            goto INSN_184B23E4E
        endif

		if (GameManager_Shared == 0)
            goto INSN_184B23F7F
        endif

		INSN_184B23E4E:
		local15[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B23EAB
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B23F9F
        endif

		INSN_184B23EAB:
		local15[2] = currentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B23EF7
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B23FBF
        endif

		INSN_184B23EF7:
		local15[3] = currentlyExecutingPefabGUID

		System.String string = System.String.Format("{0}:{1} {2} Entity prefab was not found! Hash: {3}", local15) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local21 = 0

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		INSN_184B23F5F:

		INSN_184B23F7F:

		INSN_184B23F9F:

		INSN_184B23FBF:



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
            goto INSN_184B2414B
        endif

		[instruction error - managed method being called is null]
		  = boolean2.

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_184B2414B:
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
            goto INSN_184B238F1
        endif

		if (local5 == 0)
            goto INSN_184B23A70
        endif

		INSN_184B238F1:
		local5[0] = local5
		  = .

		if (GameManager_Shared == 0)
            goto INSN_184B23950
        endif

		if (GameManager_Shared == 0)
            goto INSN_184B23A90
        endif

		INSN_184B23950:
		local5[1] = GameManager_Shared
		ProjectM.PrefabGUID currentlyExecutingPefabGUID = ProjectM.Scripting.GameManager_Shared.CurrentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B239AF
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B23AB0
        endif

		INSN_184B239AF:
		local5[2] = currentlyExecutingPefabGUID

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B239FD
        endif

		if (currentlyExecutingPefabGUID == 0)
            goto INSN_184B23AD0
        endif

		INSN_184B239FD:
		local5[3] = currentlyExecutingPefabGUID

		System.String string = System.String.Format("{0}:{1} {2} Entity prefab was not found! Hash: {3}", local5) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local12 = 0

		[instruction error - managed method being called is null]
		return string
		throw new System.NullReferenceException()

		INSN_184B23A70:

		INSN_184B23A90:

		INSN_184B23AB0:

		INSN_184B23AD0:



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


