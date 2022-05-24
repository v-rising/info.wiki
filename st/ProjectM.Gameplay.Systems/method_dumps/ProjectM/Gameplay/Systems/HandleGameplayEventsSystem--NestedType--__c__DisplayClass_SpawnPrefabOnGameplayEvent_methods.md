Type: <>c__DisplayClass_SpawnPrefabOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local4 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local9 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        T item3 = .Item

		        T item4 = .Item

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)

		            T item5 = .Item

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		                T item7 = .Item

		                ProjectM.GameplayEventIdMapping.MarkUsed()

		                T item8 = .Item

		                Unity.Entities.Entity item9 = .Item

		                Unity.Entities.Entity entity = .Instantiate(item9) //(Entity e)

		                System.Boolean boolean4 = .HasComponent(item9) //(Entity entity)

		                if (boolean4 != False)

		                    ..ctor()
		                endif
                        

		                System.Boolean boolean5 = .HasComponent(item9) //(Entity entity)

		                if (boolean5 == False)
                            goto INSN_180AA2208
                        endif

		                if (boolean5 != False)
                            goto INSN_180AA21F2
                        endif

		                INSN_180AA21F2:

		                INSN_180AA2208:

		                System.Boolean boolean6 = .HasComponent(item9) //(Entity entity)

		                if (boolean6 == False)
                            goto INSN_180AA2297
                        endif

		                [instruction error - managed method being called is null]
		                  = boolean6.

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]

		                INSN_180AA2297:
		                Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		                System.Boolean boolean7 = .HasComponent(spellSource2) //(Entity entity)

		                if (boolean7 == False)
                            goto INSN_180AA2380
                        endif

		                T item10 = .Item
		                  = .

		                [instruction error - managed method being called is null]
		                  = .

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]

		                INSN_180AA2380:

		                System.Boolean boolean8 = .HasComponent(item9) //(Entity entity)

		                if (boolean8 == False)
                            goto INSN_180AA24EB
                        endif

		                T item11 = .Item
		                  = .

		                ProjectM.EntityCreator item12 = .Item
		                Unity.Entities.Entity spellSource3 = gameplayEvent.SpellSource

		                System.Boolean boolean9 = .HasComponent(spellSource3) //(Entity entity)

		                if (boolean9 == False)
                            goto INSN_180AA243F
                        endif

		                T item13 = .Item

		                INSN_180AA243F:

		                ProjectM.EntityCreator item14 = .Item

		                ProjectM.EntityCreator item15 = .Item
		                Unity.Entities.Entity target = gameplayEvent.Target

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]

		                INSN_180AA24EB:

		                System.Boolean boolean10 = .HasComponent(item9) //(Entity entity)

		                if (boolean10 == False)
                            goto INSN_180AA25FC
                        endif

		                System.Boolean boolean11 = .HasComponent(item9) //(Entity entity)

		                if (boolean11 != False)
                            goto INSN_180AA25FC
                        endif
		                Unity.Entities.Entity spellSource4 = gameplayEvent.SpellSource

		                System.Boolean boolean12 = .HasComponent(spellSource4) //(Entity entity)

		                if (boolean12 == False)
                            goto INSN_180AA25FC
                        endif

		                T item16 = .Item
		                  = .

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]

		                System.Boolean boolean13 = .HasComponent(item9) //(Entity entity)

		                if (boolean13 == False)
                            goto INSN_180AA25F5
                        endif

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]

		                INSN_180AA25F5:

		                INSN_180AA25FC:
		            endif
                    
		        endif
                
		        local9 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.SpawnPrefabOnGameplayEvent> getSpawnPrefabEvents = displayClass.getSpawnPrefabEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getSpawnPrefabEvents = getSpawnPrefabEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getSpawnPrefabEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.GameplayEvent gameplayEvent = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Attach> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Attach>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Attach_0 = constant19
		this._ComponentDataFromEntity_Attach_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_EntityOwner_1 = constant23
		this._ComponentDataFromEntity_EntityOwner_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCreator> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.EntityCreator>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_EntityCreator_2 = constant27
		this._ComponentDataFromEntity_EntityCreator_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.AbilityState>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_AbilityState_3 = constant31
		this._ComponentDataFromEntity_AbilityState_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_SpellTarget_4 = constant35
		this._ComponentDataFromEntity_SpellTarget_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity6 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Translation_5 = constant39
		this._ComponentDataFromEntity_Translation_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.GetOwnerTranslationOnSpawn> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.GetOwnerTranslationOnSpawn>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_GetOwnerTranslationOnSpawn_6 = constant43
		this._ComponentDataFromEntity_GetOwnerTranslationOnSpawn_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_LastTranslation_7 = constant45
		this._ComponentDataFromEntity_LastTranslation_7.m_Cache = m_Cache8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001388$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent <>c__DisplayClass_SpawnPrefabOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent>()
		return


