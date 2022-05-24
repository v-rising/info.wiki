Type: <>c__DisplayClass_RemoveBuffOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		    System.Boolean boolean2 = .HasComponent(spellSource2) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        ..ctor(3) //(Allocator allocator)
		        ulong local13 = 0

		        System.Int32 length = .Length

		        if (length > 0)
		            Unity.Entities.Entity target = gameplayEvent.Target

		            System.Boolean boolean3 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>(local3, target) //(NativeList`1 list, U value)

		            if (boolean3 == False)

		                Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		                T item4 = .Item

		                T item5 = .Item

		                System.Boolean boolean4 = ProjectM.GameplayEventIdMapping.Check()

		                if (boolean4 != False)

		                    T item6 = .Item

		                    if (item6 != 0)
		                    else
		                        Unity.Entities.Entity target2 = gameplayEvent.Target
		                    endif
                            

		                    System.Boolean boolean5 = .HasComponent(target2) //(Entity entity)

		                    if (boolean5 == False)
                                goto INSN_180A9ED0C
                            endif
		                    Unity.Entities.Entity target3 = gameplayEvent.Target

		                    T item7 = .Item

		                    System.Boolean boolean6 = .CheckConditionGroup()

		                    if (boolean6 == False)
                                goto INSN_180A9ED05
                            endif

		                    Unity.Entities.DynamicBuffer`1<T> item8 = .Item

		                    T item9 = .Item

		                    ProjectM.GameplayEventIdMapping.MarkUsed()

		                    Unity.Entities.DynamicBuffer`1<T> item10 = .Item
		                    ulong local39 = 0

		                    System.Int32 length2 = .Length

		                    if (length2 <= 0)
                                goto INSN_180A9ED05
                            endif

		                    T item11 = .Item
		                    ulong local43 = 0
		                      = .

		                    System.Int32 length3 = .Length

		                    if (length3 <= 0)
                                goto INSN_180A9ECE8
                            endif

		                    T item12 = .Item

		                    if ( != local13)
                                goto INSN_180A9ECA2
                            endif

		                    if (item12 != 0)
                                goto INSN_180A9EBE2
                            endif

		                    [instruction error - managed method being called is null]

		                    if (item12 != 0)
                                goto INSN_180A9ECA2
                            endif

		                    INSN_180A9EBE2:

		                    System.Boolean boolean7 = target3.HasValue()

		                    if (boolean7 != False)
                                goto INSN_180A9EC52
                            endif

		                    System.Boolean boolean8 = .HasComponent(target3) //(Entity entity)

		                    if (boolean8 == False)
                                goto INSN_180A9ECA2
                            endif

		                    T item13 = .Item

		                    INSN_180A9EC52:

		                    T item14 = .Item

		                    [instruction error - managed method being called is null]

		                    if (item14 == 0)
                                goto INSN_180A9ECA2
                            endif

		                    System.Boolean boolean9 = .HasComponent(target3) //(Entity entity)

		                    if (boolean9 != False)
                                goto INSN_180A9ECBE
                            endif

		                    INSN_180A9ECA2:
		                    local43 += 1

		                    System.Int32 length4 = .Length

		                    INSN_180A9ECBE:
		                    Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer

		                    ProjectM.Shared.DestroyUtility.DestroyWithReason(commandBuffer, target3, 2, 2) //(EntityCommandBuffer commandBuffer, Entity entity, DestroyReason reason, DestroyDebugReason debugReason)

		                    INSN_180A9ECE8:
		                    local39 += 1

		                    System.Int32 length5 = .Length

		                    INSN_180A9ED05:
		                endif
                        
		                local13 += 1

		                System.Int32 length6 = .Length
		            endif
                    

		            .Dispose()
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.RemoveBuffOnGameplayEvent> getRemoveBuffEvents = displayClass.getRemoveBuffEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getRemoveBuffEvents = getRemoveBuffEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.RemoveBuffOnGameplayEventEntry> getRemoveBuffEventEntries = displayClass.getRemoveBuffEventEntries
		this.getRemoveBuffEventEntries = getRemoveBuffEventEntries
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = displayClass.getAttachedBuffer
		this.getAttachedBuffer = getAttachedBuffer
		this. = 
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGuid = displayClass.getPrefabGuid
		Unity.Entities.LookupCache m_Cache = displayClass.getPrefabGuid.m_Cache
		this.getPrefabGuid = getPrefabGuid
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.getPrefabGuid.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getBuffCategory.m_Cache
		this.commandBuffer = commandBuffer
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.BuffCategory> getBuffCategory = displayClass.getBuffCategory
		this.getBuffCategory = getBuffCategory
		this.getBuffCategory.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getRemoveBuffEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.RemoveBuffOnGameplayEventEntry> getRemoveBuffEventEntries = this.getRemoveBuffEventEntries
		displayClass.getRemoveBuffEventEntries = getRemoveBuffEventEntries
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = this.getAttachedBuffer
		displayClass.getAttachedBuffer = getAttachedBuffer
		displayClass. = 
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGuid = this.getPrefabGuid
		Unity.Entities.LookupCache m_Cache = this.getPrefabGuid.m_Cache
		displayClass.getPrefabGuid = getPrefabGuid
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.getPrefabGuid.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getBuffCategory.m_Cache
		displayClass.commandBuffer = commandBuffer
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.BuffCategory> getBuffCategory = this.getBuffCategory
		displayClass.getBuffCategory = getBuffCategory
		displayClass.getBuffCategory.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000137F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent <>c__DisplayClass_RemoveBuffOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent>()
		return


