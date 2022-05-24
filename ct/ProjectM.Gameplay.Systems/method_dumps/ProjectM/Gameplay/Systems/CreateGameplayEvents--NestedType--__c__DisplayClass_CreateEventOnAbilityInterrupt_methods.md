Type: <>c__DisplayClass_CreateEventOnAbilityInterrupt


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt
	System.Void OriginalLambdaBody(ProjectM.AbilityInterruptedEvent& interruptedEvent)
		Unity.Entities.Entity ability = interruptedEvent.Ability
		ulong local3 = 0

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    System.Boolean boolean2 = this.HasComponent()

		    if (boolean2 != False)

		        ..ctor(2) //(Allocator allocator)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		        .AddRange()

		        .Add()
		        ulong local12 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            T item3 = .Item
		              = .

		            System.Boolean boolean3 = .HasComponent()

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		                ulong local17 = 0

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    T item5 = .Item
		                      = .

		                    if ( != constant44)
		                          = .

		                        if (constant44 == 1)

		                            if (item5 == 3)
		                                System.Int32 128 = 128

		                                T item6 = .Item
		                                System.Int32 160 = 160
		                                  = .

		                                T item7 = .Item
		                                  = local12.

		                                ProjectM.GameplayEvent.Create()
		                            endif
                                    
		                            local17 += 1

		                            System.Int32 length3 = .Length
		                        endif
                                
		                        local12 += 1

		                        System.Int32 length4 = .Length
		                    endif
                            
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = displayClass.getAttachedBuffer
		  = displayClass.
		this.getAttachedBuffer = getAttachedBuffer
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnAbilityTrigger> getCreateGameplayEventOnAbilityTrigger = displayClass.getCreateGameplayEventOnAbilityTrigger
		this.getCreateGameplayEventOnAbilityTrigger = getCreateGameplayEventOnAbilityTrigger
		this. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		  = this.
		displayClass.getAttachedBuffer = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnAbilityTrigger> getCreateGameplayEventOnAbilityTrigger = this.getCreateGameplayEventOnAbilityTrigger
		displayClass.getCreateGameplayEventOnAbilityTrigger = getCreateGameplayEventOnAbilityTrigger
		displayClass. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityInterruptedEvent abilityInterruptedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEvents componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEvents componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityState>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityState_0 = constant14
		this._ComponentDataFromEntity_AbilityState_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant18
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Rotation_2 = constant20
		this._ComponentDataFromEntity_Rotation_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000012B9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt <>c__DisplayClass_CreateEventOnAbilityInterrupt = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt>()
		return


