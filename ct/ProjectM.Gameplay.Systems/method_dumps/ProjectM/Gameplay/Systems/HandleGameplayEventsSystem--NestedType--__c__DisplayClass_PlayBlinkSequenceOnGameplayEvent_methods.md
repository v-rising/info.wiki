Type: <>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent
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

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		                T item7 = .Item

		                ProjectM.GameplayEventIdMapping.MarkUsed()
		                Unity.Entities.Entity networkedSequence = this.networkedSequence

		                Unity.Entities.Entity entity = .Instantiate(networkedSequence) //(Entity e)

		                T item8 = .Item

		                [instruction error - managed method being called is null]

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]
		                System.Single single = gameplayEvent.Position.z

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]
		                Unity.Mathematics.quaternion rotation = gameplayEvent.Rotation

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]
		            endif
                    
		        endif
                
		        local8 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_3& displayClass)
		  = displayClass.
		this.getPlayBlinkEvents = constant2
		this. = 
		this.getEventIdMappings = 0
		this. = 0
		this.spawnCommandBuffer = 0
		this.networkedSequence = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_3& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.getPlayBlinkEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.CS$<>8__locals3.getEventIdMappings = getEventIdMappings
		displayClass. = 
		displayClass.CS$<>8__locals3.serverTime = serverTime
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		Unity.Entities.Entity networkedSequence = this.networkedSequence
		displayClass.CS$<>8__locals3.spawnCommandBuffer = spawnCommandBuffer
		displayClass.CS$<>8__locals3.networkedSequence = networkedSequence
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_3& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_3& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000136D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent <>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent>()
		return


