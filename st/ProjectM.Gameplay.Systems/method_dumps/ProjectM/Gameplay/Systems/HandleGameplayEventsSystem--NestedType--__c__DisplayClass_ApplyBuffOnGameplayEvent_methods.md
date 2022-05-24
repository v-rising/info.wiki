Type: <>c__DisplayClass_ApplyBuffOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource
		ulong local5 = 0

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		    System.Boolean boolean2 = .HasComponent(spellSource2) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        System.Int32 length = .Length

		        if (length > 0)

		            T item3 = .Item
		              = .
		              = .

		            Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		            System.Boolean boolean3 = ProjectM.GameplayEventIdMapping.Check()

		            if (boolean3 != False)

		                System.Boolean boolean4 = .CheckConditionGroup()

		                if (boolean4 != False)

		                    Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		                    T item6 = .Item
		                      = .
		                      = .

		                    ProjectM.GameplayEventIdMapping.MarkUsed()

		                    System.Int32 length2 = .Length

		                    if (length2 > 0)

		                        ProjectM.ApplyBuffOnGameplayEventEntry item7 = .Item

		                        if (item7 == local5)

		                            ProjectM.ApplyBuffOnGameplayEventEntry item8 = .Item
		                            System.Int32 local32 = item8.EventIndex

		                            System.Boolean boolean5 = .TryGetValue()

		                            if (boolean5 != False)

		                                if ( != 1)

		                                    if ( != 2)
		                                    else
		                                    else
		                                    endif
                                            

		                                    if (local5 == 0)
                                                goto INSN_18051E787
                                            endif

		                                    if (local5 == 2)
                                                goto INSN_18051E781
                                            endif

		                                    if (local5 == 1)
                                                goto INSN_18051E77C
                                            endif

		                                    INSN_18051E77C:

		                                    INSN_18051E781:

		                                    INSN_18051E787:

		                                    T item9 = .Item
		                                      = .
		                                    System.Boolean local44 =  == 3

		                                    System.Boolean boolean6 = ProjectM.BuffUtility.TrySpawnBuff()

		                                    if (boolean6 == False)
                                                goto INSN_18051E9D4
                                            endif

		                                    System.Boolean boolean7 = .HasComponent()

		                                    if (boolean7 == False)
                                                goto INSN_18051E9CD
                                            endif

		                                    ProjectM.SpellTarget item10 = .Item

		                                    T item11 = .Item
		                                      = .
		                                      = .

		                                    if (item11 != 0)
                                                goto INSN_18051E902
                                            endif
		                                    Unity.Entities.Entity spellSource3 = gameplayEvent.SpellSource

		                                    System.Boolean boolean8 = .HasComponent(spellSource3) //(Entity entity)

		                                    if (boolean8 == False)
                                                goto INSN_18051E902
                                            endif

		                                    T item12 = .Item

		                                    INSN_18051E902:

		                                    T item13 = .Item
		                                      = .
		                                      = .

		                                    if (item13 == 1)
                                                goto INSN_18051E98B
                                            endif

		                                    T item14 = .Item
		                                      = .
		                                      = .

		                                    if (item14 != 2)
                                                goto INSN_18051E994
                                            endif

		                                    INSN_18051E98B:
		                                    Unity.Entities.Entity target = gameplayEvent.Target

		                                    INSN_18051E994:

		                                    .SetComponent<ProjectM.SpellTarget>(local5, local5) //(Entity e, T component)

		                                    INSN_18051E9CD:
		                                endif
                                        
		                                local5 += 1

		                                System.Int32 length3 = .Length
		                            endif
                                    
		                        endif
                                
		                        local5 += 1

		                        System.Int32 length4 = .Length
		                    endif
                            
		                endif
                        
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.ApplyBuffOnGameplayEvent> getApplyBuffEvents = displayClass.getApplyBuffEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getApplyBuffEvents = getApplyBuffEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.ApplyBuffOnGameplayEventEntry> getApplyBuffEventEntries = displayClass.getApplyBuffEventEntries
		this.getApplyBuffEventEntries = getApplyBuffEventEntries
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe healthCommandBuffer = displayClass.healthCommandBuffer
		this.healthCommandBuffer = healthCommandBuffer
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = healthCommandBuffer
		this.getBuffComponentFuncs = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getApplyBuffEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.ApplyBuffOnGameplayEventEntry> getApplyBuffEventEntries = this.getApplyBuffEventEntries
		displayClass.getApplyBuffEventEntries = getApplyBuffEventEntries
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		displayClass.healthCommandBuffer = healthCommandBuffer
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = healthCommandBuffer
		displayClass.getBuffComponentFuncs = constant4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_SpellTarget_0 = constant10
		this._ComponentDataFromEntity_SpellTarget_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001376$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent <>c__DisplayClass_ApplyBuffOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent>()
		return


