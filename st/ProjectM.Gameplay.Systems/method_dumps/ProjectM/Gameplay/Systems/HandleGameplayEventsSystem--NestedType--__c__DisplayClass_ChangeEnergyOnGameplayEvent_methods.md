Type: <>c__DisplayClass_ChangeEnergyOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = this.HasComponent(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)
		        ulong local11 = 0

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        T item3 = .Item
		          = .

		        T item4 = .Item
		          = .

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)

		            T item5 = .Item
		              = .

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		                T item7 = .Item
		                  = .

		                ProjectM.GameplayEventIdMapping.MarkUsed()
		                Unity.Entities.Entity target = gameplayEvent.Target

		                T item8 = .Item
		                  = .

		                if (item8 == 0)
		                endif
                        

		                System.Boolean boolean4 = .HasComponent(target) //(Entity entity)

		                if (boolean4 == False)
                            goto INSN_180A9398B
                        endif

		                T item9 = .Item
		                  = .

		                if (local11 <= constant58)
                            goto INSN_180A9394F
                        endif

		                T item10 = .Item
		                  = .

		                if (local11 <= constant58)
                            goto INSN_180A9394F
                        endif

		                T item11 = .Item
		                  = .

		                INSN_180A9394F:
		                EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		                ulong local38 = 0

		                [instruction error - managed method being called is null]

		                Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		            endif
                    
		            local8 += 1

		            System.Int32 length2 = .Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_2& displayClass)
		  = displayClass.
		this.getChangeEnergyEvents = constant2
		this. = 
		this.getEventIdMappings = 0
		this. = 0
		this.healthCommandBuffer = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_2& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.getChangeEnergyEvents = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.CS$<>8__locals2.getEventIdMappings = getEventIdMappings
		displayClass. = 
		displayClass.CS$<>8__locals2.serverTime = serverTime
		EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		displayClass.CS$<>8__locals2.healthCommandBuffer = healthCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_2& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_2& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Energy> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Energy>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Energy_0 = constant10
		this._ComponentDataFromEntity_Energy_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001325$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent <>c__DisplayClass_ChangeEnergyOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent>()
		return


