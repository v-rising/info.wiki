Type: <>c__DisplayClass_TriggerCounterOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local4 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local9 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.TriggerCounterOnGameplayEvent item2 = .Item

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		        System.Int32 local16 = item2.EventIdIndex

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)
		            Unity.Entities.Entity target = gameplayEvent.Target

		            System.Boolean boolean3 = .HasComponent(target) //(Entity entity)

		            if (boolean3 != False)
                        goto INSN_1808213A6
                    endif
		        endif
                
		        local9 += 1

		        System.Int32 length2 = .Length

		        INSN_1808213A6:

		        Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		        ulong local24 = 0

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_1808216F5
                endif

		        T item5 = .Item
		          = .

		        System.Boolean boolean4 = this.HasComponent()

		        if (boolean4 == False)
                    goto INSN_180821665
                endif

		        System.Boolean boolean5 = this.HasComponent(local9) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_18082165E
                endif

		        Unity.Entities.DynamicBuffer`1<T> item6 = this.Item
		        ulong local31 = 0

		        System.Int32 length4 = .Length

		        if (length4 <= 0)
                    goto INSN_18082165E
                endif

		        T item7 = .Item
		        Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource
		          = .

		        System.Boolean boolean6 = local24.HasComponent(spellSource2) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_1808215BB
                endif
		        Unity.Entities.Entity spellSource3 = gameplayEvent.SpellSource

		        System.Boolean boolean7 = local24.HasComponent(spellSource3) //(Entity entity)

		        if (boolean7 == False)
                    goto INSN_1808215BB
                endif

		        Unity.Entities.DynamicBuffer`1<T> item8 = local24.Item

		        Unity.Entities.DynamicBuffer`1<T> item9 = local24.Item

		        System.Boolean boolean8 = local24.CheckConditionGroup()

		        if (boolean8 == False)
                    goto INSN_18082163C
                endif

		        INSN_1808215BB:

		        Unity.Entities.Entity entity = local24.CreateEntity()

		        local24.AddComponent<ProjectM.CounterTriggerEvent>()

		        local24.AddComponent<ProjectM.EntityOwner>()

		        INSN_18082163C:
		        local31 += 1

		        System.Int32 length5 = .Length

		        INSN_18082165E:

		        INSN_180821665:
		        local24 += 1

		        System.Int32 length6 = .Length

		        Unity.Entities.DynamicBuffer`1<T> item10 = .Item
		        System.Int32 local58 = item2.EventIdIndex

		        ProjectM.GameplayEventIdMapping.MarkUsed()

		        .DestroyEntity()

		        INSN_1808216F5:
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.TriggerCounterOnGameplayEvent> getCounterTriggers = displayClass.getCounterTriggers
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getCounterTriggers = getCounterTriggers
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = displayClass.getAttachedBuffer
		this.getAttachedBuffer = getAttachedBuffer
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getBuff.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = displayClass.getBuff
		this.getBuff = getBuff
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnCounterTrigger> getCreateGameplayEventsOnCounterTrigger = displayClass.getCreateGameplayEventsOnCounterTrigger
		this.getBuff.m_Cache = m_Cache
		  = displayClass.
		this.getCreateGameplayEventsOnCounterTrigger = getCreateGameplayEventsOnCounterTrigger
		this. = m_Cache
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayCondition> getGameplayConditions = displayClass.getGameplayConditions
		this.getGameplayConditions = getGameplayConditions
		this. = m_Cache
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayConditionGroup> getGameplayConditionsGroups = displayClass.getGameplayConditionsGroups
		this.getGameplayConditionsGroups = getGameplayConditionsGroups
		this. = m_Cache
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getCounterTriggers = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = this.getAttachedBuffer
		displayClass.getAttachedBuffer = getAttachedBuffer
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getBuff.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = this.getBuff
		displayClass.getBuff = getBuff
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnCounterTrigger> getCreateGameplayEventsOnCounterTrigger = this.getCreateGameplayEventsOnCounterTrigger
		displayClass.getBuff.m_Cache = m_Cache
		  = this.
		displayClass.getCreateGameplayEventsOnCounterTrigger = getCreateGameplayEventsOnCounterTrigger
		displayClass. = m_Cache
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayCondition> getGameplayConditions = this.getGameplayConditions
		displayClass.getGameplayConditions = getGameplayConditions
		displayClass. = m_Cache
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayConditionGroup> getGameplayConditionsGroups = this.getGameplayConditionsGroups
		displayClass.getGameplayConditionsGroups = getGameplayConditionsGroups
		displayClass. = m_Cache
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEvents componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEvents componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001268$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent <>c__DisplayClass_TriggerCounterOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent>()
		return


