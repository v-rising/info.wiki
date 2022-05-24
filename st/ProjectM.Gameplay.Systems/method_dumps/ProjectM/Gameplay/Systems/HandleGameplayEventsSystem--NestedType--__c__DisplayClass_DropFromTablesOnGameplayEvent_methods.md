Type: <>c__DisplayClass_DropFromTablesOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)
		                Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		                System.Boolean boolean4 = .HasComponent(spellSource2) //(Entity entity)

		                if (boolean4 == False)
		                    Unity.Entities.Entity target = gameplayEvent.Target

		                    System.Boolean boolean5 = .HasComponent(target) //(Entity entity)

		                    if (boolean5 == False)
                                goto INSN_180A96B63
                            endif
		                else
		                endif
                        

		                Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		                if (constant41 == 0)
                            goto INSN_180A96A6D
                        endif

		                if (constant41 != 0)
                            goto INSN_180A96B09
                        endif

		                INSN_180A96A6D:

		                if (constant41 != 1)
                            goto INSN_180A96A78
                        endif

		                INSN_180A96A78:
		                Unity.Entities.Entity target2 = gameplayEvent.Target

		                System.Boolean boolean6 = .HasComponent(target2) //(Entity entity)

		                if (boolean6 == False)
                            goto INSN_180A96B63
                        endif

		                T item5 = .Item
		                ulong local30 = 0
		                  = .

		                [instruction error - managed method being called is null]

		                .ExecuteDropOnGround()

		                INSN_180A96B09:

		                Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		                T item7 = .Item
		                  = .

		                ProjectM.GameplayEventIdMapping.MarkUsed()
		            endif
                    
		            local8 += 1

		            System.Int32 length2 = .Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.DropFromTablesOnGameplayEvent> getDropTableEvents = displayClass.getDropTableEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getDropTableEvents = getDropTableEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		Unity.Entities.BufferFromEntity`1<ProjectM.DropTableBuffer> getDropTableBuffer = displayClass.getDropTableBuffer
		  = displayClass.
		this.getDropTableBuffer = getDropTableBuffer
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getTranslation.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		this.getTranslation = getTranslation
		this.getTranslation.m_Cache = m_Cache
		this.createDropTableItemsJob = getTranslation
		this.createDropTableItemsJob = m_Cache
		this.createDropTableItemsJob = getTranslation
		this.createDropTableItemsJob = m_Cache
		this.createDropTableItemsJob = getTranslation
		this.createDropTableItemsJob = m_Cache
		this.createDropTableItemsJob = getTranslation
		this.createDropTableItemsJob = getTranslation
		this.createDropTableItemsJob = m_Cache
		this.createDropTableItemsJob = getTranslation
		this.createDropTableItemsJob = constant3
		Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped> relicsDroppedBuffer = displayClass.relicsDroppedBuffer
		this.relicsDroppedBuffer = relicsDroppedBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getDropTableEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		Unity.Entities.BufferFromEntity`1<ProjectM.DropTableBuffer> getDropTableBuffer = this.getDropTableBuffer
		  = this.
		displayClass.getDropTableBuffer = getDropTableBuffer
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getTranslation.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		displayClass.getTranslation = getTranslation
		displayClass.getTranslation.m_Cache = m_Cache
		displayClass.createDropTableItemsJob = getTranslation
		displayClass.createDropTableItemsJob = m_Cache
		displayClass.createDropTableItemsJob = getTranslation
		displayClass.createDropTableItemsJob = m_Cache
		displayClass.createDropTableItemsJob = getTranslation
		displayClass.createDropTableItemsJob = m_Cache
		displayClass.createDropTableItemsJob = getTranslation
		displayClass.createDropTableItemsJob = getTranslation
		displayClass.createDropTableItemsJob = m_Cache
		displayClass.createDropTableItemsJob = getTranslation
		displayClass.createDropTableItemsJob = constant5
		Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped> relicsDroppedBuffer = this.relicsDroppedBuffer
		displayClass.relicsDroppedBuffer = relicsDroppedBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000135B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent <>c__DisplayClass_DropFromTablesOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent>()
		return


