Type: <>c__DisplayClass_PlaySequenceOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent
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

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)
		                ulong local22 = 0

		                if (local22 != 1)

		                    if (local22 != 0)

		                        if (local22 != 3)

		                            if (local22 == 2)
		                                Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		                                System.Boolean boolean4 = .HasComponent(spellSource2) //(Entity entity)

		                                if (boolean4 != False)

		                                    T item4 = .Item
		                                      = .
		                                else
		                                else
		                                else
		                                    Unity.Entities.Entity target = gameplayEvent.Target

		                                    System.Boolean boolean5 = .HasComponent(target) //(Entity entity)

		                                    if (boolean5 == False)
                                                goto INSN_1821CA9E6
                                            endif

		                                    T item5 = .Item
		                                else

		                                    System.Boolean boolean6 = .HasComponent()

		                                    if (boolean6 == False)
                                                goto INSN_1821CA9E6
                                            endif

		                                    T item6 = .Item
		                                endif
                                        
		                                  = .
		                            endif
                                    

		                            if (item6 == 1)
                                        goto INSN_1821CA7F8
                                    endif

		                            if (item6 == 0)
                                        goto INSN_1821CA7CC
                                    endif

		                            if (item6 == 3)
                                        goto INSN_1821CA7A0
                                    endif

		                            if (item6 != 2)
                                        goto INSN_1821CAA4E
                                    endif
		                            Unity.Entities.Entity spellSource3 = gameplayEvent.SpellSource

		                            System.Boolean boolean7 = .HasComponent(spellSource3) //(Entity entity)

		                            if (boolean7 == False)
                                        goto INSN_1821CA796
                                    endif

		                            INSN_1821CA796:

		                            INSN_1821CA7A0:
		                            Unity.Entities.Entity spellSource4 = gameplayEvent.SpellSource

		                            System.Boolean boolean8 = .HasComponent(spellSource4) //(Entity entity)

		                            if (boolean8 == False)
                                        goto INSN_1821CA9E6
                                    endif

		                            INSN_1821CA7CC:
		                            Unity.Entities.Entity target2 = gameplayEvent.Target

		                            System.Boolean boolean9 = .HasComponent(target2) //(Entity entity)

		                            if (boolean9 == False)
                                        goto INSN_1821CA9E6
                                    endif

		                            INSN_1821CA7F8:

		                            System.Boolean boolean10 = .HasComponent()

		                            if (boolean10 == False)
                                        goto INSN_1821CA9E6
                                    endif

		                            T item7 = .Item

		                            Unity.Entities.DynamicBuffer`1<T> item8 = .Item

		                            T item9 = .Item

		                            ProjectM.GameplayEventIdMapping.MarkUsed()
		                            Unity.Entities.Entity networkedSequence = this.networkedSequence

		                            Unity.Entities.Entity entity = .Instantiate(networkedSequence) //(Entity e)
		                            ulong local56 = 0

		                            [instruction error - managed method being called is null]
		                              = local56.

		                            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                            [instruction error - managed method being called is null]

		                            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                            [instruction error - managed method being called is null]

		                            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                            [instruction error - managed method being called is null]

		                            INSN_1821CA9E6:
		                        endif
                                
		                        local8 += 1

		                        System.Int32 length2 = .Length
		                    endif
                            
		                endif
                        
		                return

		                INSN_1821CAA4E:
		                System.NotImplementedException notImplementedException = new System.NotImplementedException()

		                notImplementedException..ctor()
		            endif
                    
		            System.NotImplementedException notImplementedException2 = new System.NotImplementedException()

		            notImplementedException2..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.PlaySequenceOnGameplayEvent> getPlaySequenceEvents = displayClass.getPlaySequenceEvents
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getPlaySequenceEvents = getPlaySequenceEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		Unity.Entities.Entity networkedSequence = displayClass.networkedSequence
		this.spawnCommandBuffer = spawnCommandBuffer
		this.networkedSequence = networkedSequence
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getPlaySequenceEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		Unity.Entities.Entity networkedSequence = this.networkedSequence
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		displayClass.networkedSequence = networkedSequence
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant13
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant15
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001352$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent <>c__DisplayClass_PlaySequenceOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent>()
		return


