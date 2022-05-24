Type: <>c__DisplayClass_DestroyOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		    System.Boolean boolean2 = .HasComponent(spellSource2) //(Entity entity)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length > 0)
		        ulong local13 = 0

		        [instruction error - managed method being called is null]

		        T item2 = local13.Item

		        if (local13 != 0)

		            if (local13 != 0)

		                if (local13 != 0)

		                    if (local13 == 1)
		                    else
		                        Unity.Entities.Entity spellSource3 = gameplayEvent.SpellSource

		                        System.Boolean boolean3 = .HasComponent(spellSource3) //(Entity entity)

		                        if (boolean3 != False)

		                            T item3 = .Item
		                        else

		                            System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		                            if (boolean4 != False)

		                                ProjectM.EntityOwner item4 = .Item
		                            else
		                                Unity.Entities.Entity spellSource4 = gameplayEvent.SpellSource
		                            endif
                                    
		                            ulong local23 = 0

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            if (item2 != 0)
                                        goto INSN_1821C338C
                                    endif
		                            Unity.Entities.Entity spellSource5 = gameplayEvent.SpellSource
		                            Unity.Entities.Entity target = gameplayEvent.Target

		                            T item5 = spellSource4.Item

		                            System.Boolean boolean5 = spellSource4.CheckConditionGroup()

		                            if (boolean5 == False)
                                        goto INSN_1821C325C
                                    endif

		                            Unity.Entities.DynamicBuffer`1<T> item6 = spellSource4.Item

		                            T item7 = spellSource4.Item

		                            T item8 = spellSource4.Item
		                            ulong local34 = 0

		                            System.Boolean boolean6 = ProjectM.GameplayEventIdMapping.Check()

		                            if (boolean6 != False)
                                        goto INSN_1821C3281
                                    endif

		                            INSN_1821C325C:
		                            local11 += 1

		                            System.Int32 length2 = spellSource4.Length

		                            if (local11 >= length2)
                                        goto INSN_1821C338C
                                    endif

		                            INSN_1821C3281:

		                            T item9 = spellSource4.Item

		                            if (item9 != 0)
                                        goto INSN_1821C3340
                                    endif

		                            System.Boolean boolean7 = spellSource4.HasComponent(spellSource4) //(Entity entity)

		                            if (boolean7 == False)
                                        goto INSN_1821C32F5
                                    endif

		                            spellSource4.set_Item()

		                            INSN_1821C32F5:
		                              = target.

		                            T item10 = spellSource4.Item

		                            ProjectM.Shared.DestroyUtility.DestroyWithReason()

		                            INSN_1821C3340:

		                            if (item10 != 1)
                                        goto INSN_1821C338C
                                    endif
		                            System.Int64 local44 = 76
		                              = target.

		                            Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()

		                            INSN_1821C338C:
		                        endif
                                
		                    endif
                            
		                    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.DestroyOnGameplayEvent> getDestroyEvents = displayClass.getDestroyEvents
		  = displayClass.
		this.getDestroyEvents = getDestroyEvents
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getDisableYield.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.YieldResourceDisable> getDisableYield = displayClass.getDisableYield
		this.getDisableYield = getDisableYield
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = displayClass.getEntityOwner
		this.getDisableYield.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getEntityOwner.m_Cache
		this.getEntityOwner = getEntityOwner
		this.getEntityOwner.m_Cache = m_Cache2
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getEventIdMappings = getEventIdMappings
		this. = m_Cache2
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		EntityCommandBufferSafe healthCommandBuffer = displayClass.healthCommandBuffer
		this.healthCommandBuffer = healthCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		  = this.
		displayClass.getDestroyEvents = constant1
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getDisableYield.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.YieldResourceDisable> getDisableYield = this.getDisableYield
		displayClass.getDisableYield = getDisableYield
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = this.getEntityOwner
		displayClass.getDisableYield.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getEntityOwner.m_Cache
		displayClass.getEntityOwner = getEntityOwner
		displayClass.getEntityOwner.m_Cache = m_Cache2
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = m_Cache2
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		displayClass.healthCommandBuffer = healthCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Buff_0 = constant12
		this._ComponentDataFromEntity_Buff_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant14
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000013A3$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent <>c__DisplayClass_DestroyOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent>()
		return


