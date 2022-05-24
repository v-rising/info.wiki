Type: <>c__DisplayClass_OnUpdate_LambdaJob5


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean aimPreviewsEnabled = ProjectM.AimPreviewUtility.AimPreviewsEnabled

		if (aimPreviewsEnabled != False)
		    Unity.Entities.Entity ability = castStartedEvent.Ability

		    System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		    if (boolean != False)

		        T item = .Item
		          = .

		        if ( == 0)

		            Unity.Entities.EntityManager entityManager = .EntityManager

		            System.Boolean boolean2 = .HasComponent<ProjectM.Network.LocalControlled>()

		            if (boolean2 == False)
                        goto INSN_181BE68D5
                    endif
		        endif
                
		        Unity.Entities.Entity ability2 = castStartedEvent.Ability

		        System.Boolean boolean3 = .HasComponent(ability2) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_181BE68D5
                endif

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        T item3 = .Item
		        ulong local18 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        ulong local20 = 0

		        Unity.Entities.EntityManager entityManager2 = .EntityManager
		        ulong local22 = 0

		        System.Boolean boolean4 = .Exists(local20) //(Entity entity)

		        if (boolean4 != False)
                    goto INSN_181BE68D5
                endif

		        System.Boolean boolean5 = .TryGetValue(local20, local22) //(TKey key, TValue& item)

		        if (boolean5 == False)
                    goto INSN_181BE68D5
                endif

		        System.Boolean boolean6 = .TryGetValue(local20, local22) //(TKey key, TValue& item)

		        if (boolean6 == False)
                    goto INSN_181BE68D5
                endif

		        Unity.Entities.Entity entity = .Instantiate(local20) //(Entity e)
		        ulong local28 = 0

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        .SetComponent<ProjectM.AbilityCastAimPreview>(entity, local28) //(Entity e, T component)

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        .SetComponent<ProjectM.AbilityCastAimPreview>()

		        .SetComponent<ProjectM.AbilityCastAimPreview>()
		        Unity.Entities.Entity abilityAimPreviewActivePrefab = this.abilityAimPreviewActivePrefab

		        Unity.Entities.Entity entity2 = .Instantiate(abilityAimPreviewActivePrefab) //(Entity e)
		        ulong local34 = 0

		        .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		        .SetComponent<ProjectM.AbilityCastAimPreview>(entity2, local34) //(Entity e, T component)

		        INSN_181BE68D5:
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void ReadFromDisplayClass(ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)
		ProjectM.AbilityCastingStateSystem_Client <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnCast> getAbilitySpawnPrefabOnCast = displayClass.getAbilitySpawnPrefabOnCast
		Unity.Entities.Entity abilityAimPreviewActivePrefab = displayClass.abilityAimPreviewActivePrefab
		  = displayClass.
		this.abilityAimPreviewActivePrefab = abilityAimPreviewActivePrefab
		this.getAbilitySpawnPrefabOnCast = getAbilitySpawnPrefabOnCast
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void WriteToDisplayClass(ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnCast> getAbilitySpawnPrefabOnCast = this.getAbilitySpawnPrefabOnCast
		Unity.Entities.Entity abilityAimPreviewActivePrefab = this.abilityAimPreviewActivePrefab
		  = this.
		displayClass.abilityAimPreviewActivePrefab = abilityAimPreviewActivePrefab
		displayClass.getAbilitySpawnPrefabOnCast = getAbilitySpawnPrefabOnCast
		displayClass. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(abilityCastStartedEvent) //(AbilityCastStartedEvent& castStartedEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void ScheduleTimeInitialize(ProjectM.AbilityCastingStateSystem_Client componentSystem, ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityCastingStateSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCastAimPreview> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityCastAimPreview>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityCastAimPreview_0 = constant10
		this._ComponentDataFromEntity_AbilityCastAimPreview_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5 <>c__DisplayClass_OnUpdate_LambdaJob5 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5>()
		return


