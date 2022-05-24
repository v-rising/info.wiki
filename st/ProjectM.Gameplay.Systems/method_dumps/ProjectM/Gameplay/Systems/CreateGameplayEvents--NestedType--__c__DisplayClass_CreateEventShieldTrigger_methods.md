Type: <>c__DisplayClass_CreateEventShieldTrigger


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DirectionalShieldTriggerEvent& triggerEvent, ProjectM.EntityOwner& entityOwner)
		ulong local4 = 0

		ProjectM.Shared.DestroyUtility.Destroy()
		Unity.Entities.Entity directionalShieldEntity = triggerEvent.DirectionalShieldEntity

		System.Boolean boolean = .HasComponent(directionalShieldEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		        ProjectM.SpellFilterEnum spellType = triggerEvent.SpellType

		        System.Boolean boolean2 = .CheckFilter()

		        if (boolean2 != False)

		            T item3 = .Item
		              = .

		            T item4 = .Item
		              = .

		            T item5 = .Item
		            Unity.Entities.Entity sender = triggerEvent.Sender
		            Unity.Entities.Entity spellEntity = triggerEvent.SpellEntity
		            ulong local26 = 0

		            ProjectM.GameplayEvent.Create()
		        endif
                
		        local11 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		  = displayClass.
		this.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger> getCreateDirectionalShieldEvents = displayClass.getCreateDirectionalShieldEvents
		this.getCreateDirectionalShieldEvents = getCreateDirectionalShieldEvents
		this. = 
		this.directionalFilterCheck = getCreateDirectionalShieldEvents
		this.directionalFilterCheck = 
		this.directionalFilterCheck = getCreateDirectionalShieldEvents
		this.directionalFilterCheck = 
		this.directionalFilterCheck = getCreateDirectionalShieldEvents
		this.directionalFilterCheck = 
		this.directionalFilterCheck = getCreateDirectionalShieldEvents
		this.directionalFilterCheck = 
		this.directionalFilterCheck = getCreateDirectionalShieldEvents
		this.directionalFilterCheck = 
		this.directionalFilterCheck = getCreateDirectionalShieldEvents
		this.directionalFilterCheck = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		  = this.
		displayClass.commandBuffer = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnDirectionalShieldTrigger> getCreateDirectionalShieldEvents = this.getCreateDirectionalShieldEvents
		displayClass.getCreateDirectionalShieldEvents = getCreateDirectionalShieldEvents
		displayClass. = 
		displayClass.directionalFilterCheck = getCreateDirectionalShieldEvents
		displayClass.directionalFilterCheck = 
		displayClass.directionalFilterCheck = getCreateDirectionalShieldEvents
		displayClass.directionalFilterCheck = 
		displayClass.directionalFilterCheck = getCreateDirectionalShieldEvents
		displayClass.directionalFilterCheck = 
		displayClass.directionalFilterCheck = getCreateDirectionalShieldEvents
		displayClass.directionalFilterCheck = 
		displayClass.directionalFilterCheck = getCreateDirectionalShieldEvents
		displayClass.directionalFilterCheck = 
		displayClass.directionalFilterCheck = getCreateDirectionalShieldEvents
		displayClass.directionalFilterCheck = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_180818117
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		ProjectM.DirectionalShieldTriggerEvent directionalShieldTriggerEvent = .For(local5) //(Int32 i)

		ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		local5 += 1

		INSN_180818117:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger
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

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000127A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger <>c__DisplayClass_CreateEventShieldTrigger = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger>()
		return


