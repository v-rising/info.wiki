Type: <>c__DisplayClass_CreateEventCounterTrigger


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CounterTriggerEvent& counterTriggerEvent, ProjectM.EntityOwner& entityOwner)
		ulong local4 = 0

		ProjectM.Shared.DestroyUtility.Destroy()
		Unity.Entities.Entity counterBuff = counterTriggerEvent.CounterBuff

		System.Boolean boolean = .HasComponent(counterBuff) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		        Unity.Entities.Entity counterBuff2 = counterTriggerEvent.CounterBuff
		          = .

		        System.Boolean boolean2 = .HasComponent(counterBuff2) //(Entity entity)

		        if (boolean2 != False)
		            Unity.Entities.Entity counterBuff3 = counterTriggerEvent.CounterBuff

		            System.Boolean boolean3 = .HasComponent(counterBuff3) //(Entity entity)

		            if (boolean3 != False)

		                System.Boolean boolean4 = .CheckConditionGroup()

		                if (boolean4 == False)
                            goto INSN_180813CF0
                        endif
		            endif
                    

		            T item3 = .Item
		              = .

		            T item4 = .Item
		              = .

		            T item5 = .Item
		            Unity.Entities.Entity sender = counterTriggerEvent.Sender
		            Unity.Entities.Entity spellTarget = counterTriggerEvent.SpellTarget
		            ulong local29 = 0

		            ProjectM.GameplayEvent.Create()

		            INSN_180813CF0:
		            local11 += 1

		            System.Int32 length2 = .Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		  = displayClass.
		this.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnCounterTrigger> getCreateCounterGameplayEvents = displayClass.getCreateCounterGameplayEvents
		this.getCreateCounterGameplayEvents = getCreateCounterGameplayEvents
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayCondition> getGameplayConditions = displayClass.getGameplayConditions
		this.getGameplayConditions = getGameplayConditions
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayConditionGroup> getGameplayConditionsGroups = displayClass.getGameplayConditionsGroups
		this.getGameplayConditionsGroups = getGameplayConditionsGroups
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		  = this.
		displayClass.commandBuffer = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnCounterTrigger> getCreateCounterGameplayEvents = this.getCreateCounterGameplayEvents
		displayClass.getCreateCounterGameplayEvents = getCreateCounterGameplayEvents
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayCondition> getGameplayConditions = this.getGameplayConditions
		displayClass.getGameplayConditions = getGameplayConditions
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayConditionGroup> getGameplayConditionsGroups = this.getGameplayConditionsGroups
		displayClass.getGameplayConditionsGroups = getGameplayConditionsGroups
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CounterTriggerEvent counterTriggerEvent = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEvents componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEvents componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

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

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001271$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger <>c__DisplayClass_CreateEventCounterTrigger = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger>()
		return


