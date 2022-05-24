Type: <>c__DisplayClass_GenerateAggroOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local4 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Int32 length = .Length

		    if (length > 0)
		        ulong local12 = 0

		        [instruction error - managed method being called is null]
		        ulong local13 = 0

		        [instruction error - managed method being called is null]

		        T item2 = .Item

		        if (constant29 != 0)

		            if (constant29 != 0)

		                if (constant29 != 0)

		                    if (constant29 == 1)
		                    else
		                        Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		                        System.Boolean boolean2 = .HasComponent(spellSource2) //(Entity entity)

		                        if (boolean2 != False)

		                            T item3 = .Item
		                        else

		                            System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		                            if (boolean3 != False)

		                                ProjectM.EntityOwner item4 = .Item
		                            else
		                                Unity.Entities.Entity spellSource3 = gameplayEvent.SpellSource
		                            endif
                                    

		                            T item5 = .Item

		                            if (constant47 == 0)
                                        goto INSN_1821C56BE
                                    endif

		                            if (constant47 == 0)
                                        goto INSN_1821C568F
                                    endif

		                            if (constant47 == 0)
                                        goto INSN_1821C5645
                                    endif

		                            if (constant47 != 1)
                                        goto INSN_1821C56C2
                                    endif

		                            INSN_1821C5645:
		                            Unity.Entities.Entity spellSource4 = gameplayEvent.SpellSource

		                            System.Boolean boolean4 = .HasComponent(spellSource4) //(Entity entity)

		                            if (boolean4 == False)
                                        goto INSN_1821C56C2
                                    endif

		                            T item6 = .Item

		                            INSN_1821C568F:

		                            System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		                            if (boolean5 == False)
                                        goto INSN_1821C56C2
                                    endif

		                            ProjectM.EntityOwner item7 = .Item

		                            INSN_1821C56BE:
		                            Unity.Entities.Entity spellSource5 = gameplayEvent.SpellSource

		                            INSN_1821C56C2:
		                            ulong local33 = 0

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            if (item7 != 0)
                                        goto INSN_1821C59DB
                                    endif
		                            ulong local35 = 0

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            if (item7 != 0)
                                        goto INSN_1821C59DB
                                    endif
		                            Unity.Entities.Entity spellSource6 = gameplayEvent.SpellSource

		                            T item8 = .Item
		                             += 448

		                            System.Boolean boolean6 = .CheckConditionGroup()

		                            if (boolean6 == False)
                                        goto INSN_1821C5A19
                                    endif

		                            Unity.Entities.DynamicBuffer`1<T> item9 = .Item

		                            T item10 = .Item

		                            T item11 = .Item

		                            System.Boolean boolean7 = ProjectM.GameplayEventIdMapping.Check()

		                            if (boolean7 == False)
                                        goto INSN_1821C5A1F
                                    endif

		                            System.Boolean boolean8 = .HasComponent(spellSource3) //(Entity entity)

		                            if (boolean8 == False)
                                        goto INSN_1821C5A1F
                                    endif

		                            System.Boolean boolean9 = .HasComponent(spellSource3) //(Entity entity)

		                            if (boolean9 == False)
                                        goto INSN_1821C5A1F
                                    endif

		                            Unity.Entities.DynamicBuffer`1<T> item12 = .Item

		                            T item13 = .Item

		                            ProjectM.GameplayEventIdMapping.MarkUsed()

		                            Unity.Entities.DynamicBuffer`1<T> item14 = .Item

		                            T item15 = .Item
		                              = .

		                            Unity.Entities.DynamicBuffer`1<T> item16 = .Item

		                            System.Int32 int32 = ProjectM.AggroUtility.Add()

		                            T item17 = .Item

		                            [instruction error - managed method being called is null]

		                            .Insert()

		                            INSN_1821C59DB:
		                        endif
                                
		                    endif
                            
		                    return

		                    INSN_1821C5A19:

		                    INSN_1821C5A1F:
		                     += 1

		                    System.Int32 length2 = .Length



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.GenerateAggroOnGameplayEvent> getGenerateAggroEvents = displayClass.getGenerateAggroEvents
		  = displayClass.
		this.getGenerateAggroEvents = getGenerateAggroEvents
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getEntityOwner.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = displayClass.getEntityOwner
		this.getEntityOwner = getEntityOwner
		this.getEntityOwner.m_Cache = m_Cache
		this.getBuffComponentFuncs = getEntityOwner
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = getEntityOwner
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = getEntityOwner
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = getEntityOwner
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = getEntityOwner
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = getEntityOwner
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = getEntityOwner
		this.getBuffComponentFuncs = m_Cache
		this.getBuffComponentFuncs = getEntityOwner
		this.getBuffComponentFuncs = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getEventIdMappings = getEventIdMappings
		this. = m_Cache
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.AggroDamageHistoryBufferElement> getAggroDamageHistoryBuffer = displayClass.getAggroDamageHistoryBuffer
		this.getAggroDamageHistoryBuffer = getAggroDamageHistoryBuffer
		this. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		  = this.
		displayClass.getGenerateAggroEvents = constant1
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getEntityOwner.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = this.getEntityOwner
		displayClass.getEntityOwner = getEntityOwner
		displayClass.getEntityOwner.m_Cache = m_Cache
		displayClass.getBuffComponentFuncs = getEntityOwner
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = getEntityOwner
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = getEntityOwner
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = getEntityOwner
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = getEntityOwner
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = getEntityOwner
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = getEntityOwner
		displayClass.getBuffComponentFuncs = m_Cache
		displayClass.getBuffComponentFuncs = getEntityOwner
		displayClass.getBuffComponentFuncs = constant2
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = m_Cache
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.AggroDamageHistoryBufferElement> getAggroDamageHistoryBuffer = this.getAggroDamageHistoryBuffer
		displayClass.getAggroDamageHistoryBuffer = getAggroDamageHistoryBuffer
		displayClass. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Health_0 = constant12
		this._ComponentDataFromEntity_Health_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AggroBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AggroBuffer_1 = constant14
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000013AC$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent <>c__DisplayClass_GenerateAggroOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent>()
		return


