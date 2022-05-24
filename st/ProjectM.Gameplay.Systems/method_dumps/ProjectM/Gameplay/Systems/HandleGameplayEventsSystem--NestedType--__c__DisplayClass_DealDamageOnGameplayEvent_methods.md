Type: <>c__DisplayClass_DealDamageOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        T item3 = .Item

		        T item4 = .Item

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)

		            T item5 = .Item
		            ulong local22 = 0

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		                T item7 = .Item

		                ProjectM.GameplayEventIdMapping.MarkUsed()
		                Unity.Entities.Entity target = gameplayEvent.Target

		                System.Boolean boolean4 = .HasComponent(target) //(Entity entity)

		                if (boolean4 != False)

		                    T item8 = .Item
		                    ulong local33 = 0

		                    [instruction error - managed method being called is null]
		                    EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer

		                    T item9 = local33.Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    Unity.Entities.Entity entity = ProjectM.DealDamageEvent.CreateDealDamageEvent()

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]
		                    Unity.Mathematics.quaternion rotation = gameplayEvent.Rotation

		                    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                    [instruction error - managed method being called is null]
		                    Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		                    System.Boolean boolean5 = .HasComponent(spellSource2) //(Entity entity)

		                    if (boolean5 != False)

		                        Unity.Entities.DynamicBuffer`1<T> item10 = .Item
		                        ulong local48 = 0

		                        System.Int32 length2 = .Length

		                        if (length2 > 0)

		                            Unity.Entities.DynamicBuffer`1<T> item11 = .Item

		                            T item12 = .Item
		                              = .

		                            T item13 = .Item
		                              = .

		                            System.Boolean boolean6 = ProjectM.GameplayEventIdMapping.Check()

		                            if (boolean6 != False)
		                                Unity.Entities.Entity target2 = gameplayEvent.Target

		                                T item14 = .Item
		                                  = .

		                                System.Boolean boolean7 = .CheckConditionGroup()

		                                if (boolean7 != False)

		                                    T item15 = .Item
		                                      = .

		                                    System.Boolean boolean8 = .TryGetValue()

		                                    if (boolean8 != False)

		                                        System.Boolean boolean9 = .HasComponent()

		                                        if (boolean9 != False)
		                                            Unity.Entities.Entity target3 = gameplayEvent.Target

		                                            System.Boolean boolean10 = .HasComponent(target3) //(Entity entity)

		                                            if (boolean10 == False)
                                                        goto INSN_180A94E63
                                                    endif

		                                            Unity.Entities.DynamicBuffer`1<T> item16 = .Item

		                                            T item17 = .Item
		                                              = .

		                                            ProjectM.GameplayEventIdMapping.MarkUsed()
		                                            Unity.Entities.Entity target4 = gameplayEvent.Target

		                                            ProjectM.EntityCategory item18 = .Item

		                                            Unity.Entities.DynamicBuffer`1<T> item19 = .Item
		                                            ulong local77 = 0

		                                            System.Int32 length3 = .Length

		                                            if (length3 <= 0)
                                                        goto INSN_180A94E63
                                                    endif

		                                            T item20 = .Item

		                                            System.Boolean isSame = .IsSame()

		                                            if (isSame != False)
                                                        goto INSN_180A94E85
                                                    endif
		                                            local77 += 1

		                                            System.Int32 length4 = .Length
		                                        else
		                                        endif
                                                
		                                        local48 += 1

		                                        System.Int32 length5 = .Length

		                                        INSN_180A94E85:
		                                        System.Int32 local84 = target2.Index

		                                        T item21 = .Item
		                                          = .

		                                        T item22 = .Item
		                                          = .
		                                          =  * .

		                                        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                                        [instruction error - managed method being called is null]
		                                    endif
                                            
		                                endif
                                        
		                            endif
                                    
		                            local8 += 1

		                            System.Int32 length6 = .Length
		                        endif
                                
		                    endif
                            
		                    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.DealDamageOnGameplayEvent> getDealDamageEvents = displayClass.getDealDamageEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getDealDamageEvents = getDealDamageEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		EntityCommandBufferSafe healthCommandBuffer = displayClass.healthCommandBuffer
		  = displayClass.
		this.healthCommandBuffer = healthCommandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.LifeLeechOnGameplayEvent> getLifeLeechEvents = displayClass.getLifeLeechEvents
		this.getLifeLeechEvents = getLifeLeechEvents
		this. = 
		  = displayClass.
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.BufferFromEntity`1<ProjectM.LifeLeechSetting> getLifeLeechSettings = displayClass.getLifeLeechSettings
		this.getLifeLeechSettings = getLifeLeechSettings
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getEntityCategory.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> getEntityCategory = displayClass.getEntityCategory
		this.getEntityCategory = getEntityCategory
		this.getEntityCategory.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getDealDamageEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		  = this.
		displayClass.healthCommandBuffer = healthCommandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.LifeLeechOnGameplayEvent> getLifeLeechEvents = this.getLifeLeechEvents
		displayClass.getLifeLeechEvents = getLifeLeechEvents
		displayClass. = 
		  = this.
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Entities.BufferFromEntity`1<ProjectM.LifeLeechSetting> getLifeLeechSettings = this.getLifeLeechSettings
		displayClass.getLifeLeechSettings = getLifeLeechSettings
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getEntityCategory.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> getEntityCategory = this.getEntityCategory
		displayClass.getEntityCategory = getEntityCategory
		displayClass.getEntityCategory.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Health_0 = constant10
		this._ComponentDataFromEntity_Health_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000132E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent <>c__DisplayClass_DealDamageOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent>()
		return


