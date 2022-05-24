Type: AbilityCastStarted_SpawnPrefabSystem_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.DestroyBarrier existingSystem3 = world3.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server
	System.Void TryRemoveBuff(Unity.Entities.Entity ability, Unity.Entities.Entity character, EntityCommandBufferSafe destroyCommandBuffer)
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityRemoveBuffCategoryOnStartCast>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.AttachedBuffer>()

		    if (boolean2 != False)

		        System.Int32 length = entityManager2.Length

		        if (length > 0)
		            ulong local13 = 0

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            T item = this.Item
		              = .

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Buff>(entityManager3, local13, local5) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean3 != False)

		                [instruction error - managed method being called is null]

		                if (boolean3 == False)
		                    ulong local18 = 0

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    T item2 = this.Item
		                      = .

		                    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.BuffCategory>(entityManager4, local18, local5) //(EntityManager entityManager, Entity entity, T& component)

		                    if (boolean4 != False)

		                        T item3 = entityManager4.Item
		                          = .

		                        ProjectM.Shared.DestroyUtility.Destroy()
		                    endif
                            
		                    local5 += 1

		                    System.Int32 length2 = entityManager3.Length
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int64 local3 = 528
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 464
		ProjectM.PrefabCollectionSystem local7 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local8 = local7._PrefabGuidToEntityMap
		ProjectM.SpawnBarrier local9 = this._SpawnBarrier
		ulong local10 = 0

		[instruction error - managed method being called is null]
		ProjectM.DestroyBarrier local12 = this._DestroyBarrier
		ulong local13 = 0

		[instruction error - managed method being called is null]
		ulong local15 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local16 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int32 2 = 2
		System.Int32 local17 = local16.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server
	static System.Void TrySpawnPrefabOnCast(Unity.Entities.EntityManager entityManager, EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnStartCast> getSpawnPrefabOnCast, ProjectM.BuffUtility/GetBuffComponentsFuncs getBuffComponentFuncs, Unity.Entities.Entity entity, System.Boolean ignoreInCombatBuff)
		ulong local8 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length > 0)
		        ulong local14 = 0

		        ProjectM.AbilitySpawnPrefabOnStartCast item2 = .Item
		        ProjectM.PrefabGUID local16 = item2.SpawnPrefab

		        System.Boolean boolean2 = prefabLookupMap.TryGetValue(local16, local8) //(TKey key, TValue& item)

		        if (boolean2 != False)

		            if ( != 0)

		                System.Boolean boolean3 = prefabLookupMap.HasComponent<ProjectM.UseCombatAnimationState>(local8) //(Entity entity)

		                if (boolean3 != False)
                            goto INSN_18121AD51
                        endif
		            endif
                    

		            System.Boolean boolean4 = prefabLookupMap.HasComponent<ProjectM.EntityOwner>()

		            if (boolean4 == False)
                        goto INSN_18121A98D
                    endif

		            ProjectM.EntityOwner componentData = prefabLookupMap.GetComponentData<ProjectM.EntityOwner>()

		            INSN_18121A98D:

		            System.Boolean boolean5 = prefabLookupMap.HasComponent<ProjectM.Buff>(local8) //(Entity entity)

		            if (boolean5 != False)
                        goto INSN_18121AA1C
                    endif

		            Unity.Entities.Entity entity = spawnCommandBuffer.Instantiate(local8) //(Entity e)

		            System.Boolean boolean6 = spawnCommandBuffer.HasComponent<ProjectM.Attach>(local8) //(Entity entity)

		            if (boolean6 == False)
                        goto INSN_18121AAE2
                    endif

		            spawnCommandBuffer..ctor()

		            INSN_18121AA1C:

		            ProjectM.AbilitySpawnPrefabOnStartCast item3 = .Item

		            if (constant52 > local14)
                        goto INSN_18121AA72
                    endif

		            INSN_18121AA72:

		            ProjectM.AbilitySpawnPrefabOnStartCast item4 = .Item

		            ..ctor(local11) //(T value)

		            System.Boolean boolean7 = ProjectM.BuffUtility.TrySpawnBuff()

		            if (boolean7 == False)
                        goto INSN_18121AD4A
                    endif

		            INSN_18121AAE2:

		            System.Boolean boolean8 = .HasComponent<Unity.Transforms.Translation>(local8) //(Entity entity)

		            if (boolean8 == False)
                        goto INSN_18121AB5C
                    endif

		            System.Boolean boolean9 = .HasComponent<Unity.Transforms.Translation>(local8) //(Entity entity)

		            if (boolean9 == False)
                        goto INSN_18121AB5C
                    endif

		            Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local8) //(Entity entity)
		              = componentData2.

		            spawnCommandBuffer.SetComponent<Unity.Transforms.Translation>()

		            INSN_18121AB5C:

		            System.Boolean boolean10 = spawnCommandBuffer.HasComponent<ProjectM.LastTranslation>(local8) //(Entity entity)

		            if (boolean10 == False)
                        goto INSN_18121ABD6
                    endif

		            System.Boolean boolean11 = spawnCommandBuffer.HasComponent<Unity.Transforms.Translation>(local8) //(Entity entity)

		            if (boolean11 == False)
                        goto INSN_18121ABD6
                    endif

		            Unity.Transforms.Translation componentData3 = spawnCommandBuffer.GetComponentData<Unity.Transforms.Translation>(local8) //(Entity entity)
		              = componentData3.

		            spawnCommandBuffer.SetComponent<ProjectM.LastTranslation>()

		            INSN_18121ABD6:

		            System.Boolean boolean12 = spawnCommandBuffer.HasComponent<ProjectM.EntityOwner>(local8) //(Entity entity)

		            if (boolean12 == False)
                        goto INSN_18121AC09
                    endif

		            spawnCommandBuffer.SetComponent<ProjectM.EntityOwner>(entity, componentData) //(Entity e, T component)

		            INSN_18121AC09:

		            System.Boolean boolean13 = spawnCommandBuffer.HasComponent<ProjectM.EntityCreator>(local8) //(Entity entity)

		            if (boolean13 == False)
                        goto INSN_18121AC7C
                    endif
		            ulong local41 = 0

		            [instruction error - managed method being called is null]
		              = boolean13.

		            spawnCommandBuffer.SetComponent<ProjectM.EntityCreator>(entity, local41) //(Entity e, T component)

		            INSN_18121AC7C:

		            System.Boolean boolean14 = spawnCommandBuffer.HasComponent<ProjectM.AbilityState>(entity) //(Entity entity)

		            if (boolean14 == False)
                        goto INSN_18121AD48
                    endif

		            ProjectM.AbilityState componentData4 = spawnCommandBuffer.GetComponentData<ProjectM.AbilityState>(entity) //(Entity entity)
		            ulong local45 = 0

		            [instruction error - managed method being called is null]
		            ProjectM.NetworkedEntity groupEntity = componentData4.GroupEntity

		            spawnCommandBuffer.AddComponent<ProjectM.AbilityOwner>(entity, local45) //(Entity e, T component)

		            INSN_18121AD48:

		            INSN_18121AD4A:
		        endif
                
		        local11 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant34' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


