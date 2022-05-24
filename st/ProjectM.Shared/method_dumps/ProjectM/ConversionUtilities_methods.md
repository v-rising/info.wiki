Type: ConversionUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionUtilities
	static System.Void DestroyEntityAndChildren(GameObjectConversionSystem conversionSystem, ProjectM.GameObjectLookupConversionSystem gameObjectLookup, UnityEngine.Transform transform)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,Unity.Entities.Entity> gameObjectToConversionEntity = gameObjectLookup.GameObjectToConversionEntity

		UnityEngine.GameObject gameObject = transform.gameObject

		System.Boolean boolean = gameObjectToConversionEntity.TryGetValue(gameObject, local3) //(TKey key, TValue& value)

		if (boolean != False)

		    ProjectM.ConversionUtilities.DestroySelfAndChildren(conversionSystem, gameObjectLookup, transform) //(GameObjectConversionSystem conversionSystem, GameObjectLookupConversionSystem gameObjectLookup, Transform transform)

		    UnityEngine.GameObject gameObject2 = transform.gameObject

		    Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		      = entities.
		      = entities.

		    System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		    if (iEnumerator == 0)
                goto INSN_1813C96E5
            endif

		    if (local3 < local18)
		        local3 += local3

		        if (local3 == local18)
                    goto INSN_1813C96CE
                endif
		        local3 += 1
		    endif
            
		      = local3.

		    Unity.Entities.EntityManager dstEntityManager = conversionSystem.DstEntityManager

		    ProjectM.ConversionUtilities.RemoveAllComponents(dstEntityManager, local3) //(EntityManager entityManager, Entity entity)
		endwhile
        
		goto INSN_1813C9760
        
		local3 += local3
		dstEntityManager += constant23

		INSN_1813C96E5:

		if (iEnumerator == 0)
            goto INSN_1813C971A
        endif

		INSN_1813C971A:

		if (local23 != 0)
            goto INSN_1813C9766
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.ConversionUtilities.RemoveAllComponents(entityManager, local3) //(EntityManager entityManager, Entity entity)
		endif
    
		return
		throw new System.NullReferenceException()

		INSN_1813C9760:
		throw new System.NullReferenceException()

		INSN_1813C9766:



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionUtilities
	static System.Void RemoveAllComponents(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SceneSection' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local9 = 0

		..ctor(typeFromHandle, local9) //(Type type, AccessMode accessModeType)

		while (local3 < )

		    if (local5 != )

		        System.Boolean boolean = .RemoveComponent()
		    endif
            
		    local3 += 1
		endwhile
        

		System.Boolean boolean2 = .AddComponent<ProjectM.DestroyedDuringConversion>(entity) //(Entity entity)
		throw new System.MissingMethodException()

		if (local13 != 0)
            goto INSN_1813CA1B0
        endif
		return

		INSN_1813CA1B0:



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionUtilities
	static System.Void DestroySelfAndChildren(GameObjectConversionSystem conversionSystem, ProjectM.GameObjectLookupConversionSystem gameObjectLookup, UnityEngine.Transform transform)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local6) //(Object x, Object y)

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,Unity.Entities.Entity> gameObjectToConversionEntity = gameObjectLookup.GameObjectToConversionEntity

		    UnityEngine.GameObject gameObject = transform.gameObject

		    System.Boolean boolean2 = gameObjectToConversionEntity.TryGetValue(gameObject, local3) //(TKey key, TValue& value)

		    if (boolean2 != False)

		        System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		        if (enumerator != 0)

		            if (local3 < local15)
		                local3 += local3
		                local3 += 1
		            endif
                    
		              = enumerator.

		            if (enumerator != 0)
                        goto INSN_1813C998C
                    endif
		             += Transform
		            enumerator += constant25

		            INSN_1813C998C:
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local18 = 0

		            if (enumerator == 0)
                        goto INSN_1813C9BEF
                    endif

		            ProjectM.ConversionUtilities.DestroySelfAndChildren()
		        endwhile
                
		        goto INSN_1813C9BF7
                
		        local3 += 1
		        ulong local21 = 0

		        if (local3 == 0)
                    goto INSN_1813C9A3A
                endif

		        INSN_1813C9A3A:

		        if (constant36 != 0)
                    goto INSN_1813C9BFD
                endif

		        if (local3 == 0)
                    goto INSN_1813C9A58
                endif
		        System.Int32 -1 = 4294967295

		        INSN_1813C9A58:

		        UnityEngine.GameObject gameObject2 = .gameObject

		        Unity.Entities.Conversion.MultiListEnumerator`1<Unity.Entities.Entity> entities = .GetEntities()
		          = entities.
		          = entities.

		        System.Collections.Generic.IEnumerator`1<T> iEnumerator = .System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		        if (iEnumerator == 0)
                    goto INSN_1813C9B75
                endif

		        if (local21 < local31)
		            local21 += local21

		            if (local21 == local31)
                        goto INSN_1813C9B5E
                    endif
		            local21 += 1
		        endif
                
		          = iEnumerator.

		        Unity.Entities.EntityManager dstEntityManager = .DstEntityManager

		        ProjectM.ConversionUtilities.RemoveAllComponents()
		    endwhile
            
		    goto INSN_1813C9C08
            
		    iEnumerator += iEnumerator
		    dstEntityManager += constant54

		    INSN_1813C9B75:

		    if (iEnumerator == 0)
                goto INSN_1813C9BAD
            endif

		    INSN_1813C9BAD:

		    if (constant57 != 0)
                goto INSN_1813C9C0E
            endif

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    ProjectM.ConversionUtilities.RemoveAllComponents(entityManager, local3) //(EntityManager entityManager, Entity entity)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1813C9BEF:

		INSN_1813C9BF7:
		throw new System.NullReferenceException()

		INSN_1813C9BFD:

		INSN_1813C9C08:
		throw new System.NullReferenceException()

		INSN_1813C9C0E:



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionUtilities
	static ProjectM.SyncedCollection GetSynced(UnityEngine.Component component)
		ProjectM.SyncedCollection syncedCollection = new ProjectM.SyncedCollection()

		syncedCollection..ctor()

		ProjectM.StunlockBehaviour[] components = component.GetComponents<ProjectM.StunlockBehaviour>()
		ulong local4 = 0
		System.Int32 length = components.Length

		if (local4 < length)
		    ProjectM.StunlockBehaviour stunlockBehaviour = components[local4]
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(stunlockBehaviour, local8) //(Object x, Object y)

		    if (boolean == False)

		        System.Boolean enabled = stunlockBehaviour.enabled

		        if (enabled != False)

		            stunlockBehaviour.GetRequiredNetworked(syncedCollection) //(SyncedCollection syncedCollection)
		        endif
                
		        local4 += 1
		    endif
            
		    return syncedCollection
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionUtilities
	static System.Boolean HasTransform(UnityEngine.Component component)
		ulong local1 = 0

		System.Boolean boolean = component.TryGetComponent<ProjectM.PrefabGuidComponent>(local1) //(T& component)

		if (boolean != False)

		    if ( != 0)
                goto INSN_1813CA04A
            endif
		endif
        

		System.Boolean boolean2 = component.TryGetComponent<ProjectM.RemoveECSTransform>(local1) //(T& component)

		if (boolean2 != False)
            goto INSN_1813CA04A
        endif
		return True

		INSN_1813CA04A:
		ulong local4 = 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionUtilities
	static System.Void StripEntityFromWorldsExcept(Unity.Entities.EntityManager dstManager, Unity.Entities.Entity entity, ProjectM.WorldType[] worlds)
		ulong local3 = 0

		if (worlds != 0)
		    System.Int32 length = worlds.Length

		    while (local3 < length)
		        local3 += 1
		    endwhile
            

		    System.Boolean boolean = .HasComponent<ProjectM.Shared.StripEntityFromWorldExcept>(entity) //(Entity entity)

		    if (boolean != False)
                goto INSN_1813CA2F9
            endif

		    System.Boolean boolean2 = .AddComponent<ProjectM.Shared.StripEntityFromWorldExcept>(entity) //(Entity entity)

		    INSN_1813CA2F9:

		    ProjectM.Shared.StripEntityFromWorldExcept componentData = .GetComponentData<ProjectM.Shared.StripEntityFromWorldExcept>(entity) //(Entity entity)
		    ProjectM.WorldType local8 = componentData.WorldType

		    .SetComponentData<ProjectM.Shared.StripEntityFromWorldExcept>()
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionUtilities
	static System.Void StripComponentFromWorldsExcept(Unity.Entities.EntityManager dstManager, Unity.Entities.Entity entity, ProjectM.WorldType[] worlds)

		System.ComponentModel.IContainer container = dstManager.Container
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionUtilities
	static System.Void PrivateStripComponentFromWorldsExcept(Unity.Entities.EntityManager dstManager, Unity.Entities.Entity entity, ProjectM.WorldType[] worlds)
		ulong local3 = 0
		ulong local4 = 0

		if (worlds != 0)
		    System.Int32 length = worlds.Length
		    ulong local6 = 0

		    while (local6 < length)
		        local6 = local3
		        local3 += 1
		        local6 = local3
		    endwhile
            

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex(typeFromHandle) //(Type type)

		    Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(typeIndex) //(Int32 typeIndex)
		    System.UInt64 stableTypeHash = typeInfo.StableTypeHash

		    System.Boolean boolean = .HasComponent<ProjectM.Shared.StripComponentFromWorldExceptBuffer>(entity) //(Entity entity)

		    if (boolean != False)
                goto INSN_180F46101
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.Shared.StripComponentFromWorldExceptBuffer> dynamicBuffer = .AddBuffer<ProjectM.Shared.StripComponentFromWorldExceptBuffer>()

		    INSN_180F46101:

		    Unity.Entities.DynamicBuffer`1<ProjectM.Shared.StripComponentFromWorldExceptBuffer> buffer = .GetBuffer<ProjectM.Shared.StripComponentFromWorldExceptBuffer>()

		    System.Int32 int32 = .Add()
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionUtilities
	static Unity.Entities.Entity GetConversionWorldEntity(GameObjectConversionSystem conversionSystem, UnityEngine.GameObject gameObject)

		Unity.Entities.World world = conversionSystem.World

		ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()

		if (existingSystem != 0)

		    if (existingSystem.Initialized != False)
		        System.Collections.Generic.Dictionary`2<UnityEngine.GameObject,Unity.Entities.Entity> gameObjectToConversionEntity = existingSystem.GameObjectToConversionEntity

		        System.Boolean boolean = gameObjectToConversionEntity.TryGetValue()

		        if (boolean != False)
		            return local2
		            throw new System.NullReferenceException()
		        endif
                
		        ulong local10 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(gameObject, local10) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_1813C9D71
                endif

		        INSN_1813C9D71:
		        throw new System.NullReferenceException()

		        System.String name = gameObject.name

		        System.String string = System.String.Concat("Couldn't find conversion world entity for gameobject '", name, "'") //(String str0, String str1, String str2)
		        System.Exception exception = new System.Exception()

		        exception..ctor(string) //(String message)
		    endif
            
		    System.Exception exception2 = new System.Exception()

		    exception2..ctor("GameObjectLookupConversionSystem wasn't initialized") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.ConversionUtilities
	static System.Void RemoveECSTransform(GameObjectConversionSystem conversionSystem, UnityEngine.GameObject gameObject)

		Unity.Entities.Entity conversionWorldEntity = ProjectM.ConversionUtilities.GetConversionWorldEntity(conversionSystem, gameObject) //(GameObjectConversionSystem conversionSystem, GameObject gameObject)

		Unity.Entities.World world = conversionSystem.World

		Unity.Entities.EntityManager entityManager = world.EntityManager

		System.Boolean boolean = .AddComponent<ProjectM.RemoveECSTransformComponent>(conversionWorldEntity) //(Entity entity)
		return
		throw new System.NullReferenceException()


