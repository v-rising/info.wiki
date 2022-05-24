Type: <>c__DisplayClass_CreateEventOnAbilityUse


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		ulong local3 = 0

		T item = .Item

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    ..ctor()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    .AddRange()

		    .Add()
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item3 = .Item
		          = .

		        System.Boolean boolean2 = .HasComponent(local11) //(Entity entity)

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		            ulong local16 = 0

		            System.Int32 length2 = .Length

		            if (length2 > 0)

		                T item5 = .Item
		                ulong local19 = 0
		                  = .
		                  = .

		                if (item5 > 0)

		                    Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		                    System.Int32 length3 = .Length

		                    if (this < length3)
		                        Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> local22 = this.getAttachedBuffer

		                        ProjectM.CreateGameplayEventsOnAbilityTriggerAbilityPrefabTargets item7 = .Item
		                        ProjectM.PrefabGUID local25 = item7.PrefabGUID

		                        [instruction error - managed method being called is null]

		                        if (item7 == 0)
		                            this += 1

		                            System.Int32 length4 = .Length
		                        else
		                        endif
                                
		                    endif
                            

		                    if (constant42 != 0)
                                goto INSN_181DAEE83
                            endif

		                    if (local19 == 0)
                                goto INSN_181DAEF71
                            endif

		                    INSN_181DAEE83:

		                    if (constant42 != 1)
                                goto INSN_181DAEF71
                            endif

		                    if (constant42 != 0)
                                goto INSN_181DAEF71
                            endif

		                    T item8 = .Item
		                     += 200
		                      = .

		                    T item9 = .Item

		                    ProjectM.GameplayEvent.Create()

		                    INSN_181DAEF71:
		                    local16 += 1

		                    System.Int32 length5 = .Length
		                endif
                        
		                local11 += 1

		                System.Int32 length6 = .Length
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = displayClass.getAttachedBuffer
		  = displayClass.
		this.getAttachedBuffer = getAttachedBuffer
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnAbilityTrigger> getCreateGameplayEventOnAbilityTrigger = displayClass.getCreateGameplayEventOnAbilityTrigger
		this.getCreateGameplayEventOnAbilityTrigger = getCreateGameplayEventOnAbilityTrigger
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnAbilityTriggerAbilityPrefabTargets> getCreateGameplayEventOnAbilityTriggerAbilityPrefabTargets = displayClass.getCreateGameplayEventOnAbilityTriggerAbilityPrefabTargets
		this.getCreateGameplayEventOnAbilityTriggerAbilityPrefabTargets = getCreateGameplayEventOnAbilityTriggerAbilityPrefabTargets
		this. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		  = this.
		displayClass.getAttachedBuffer = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnAbilityTrigger> getCreateGameplayEventOnAbilityTrigger = this.getCreateGameplayEventOnAbilityTrigger
		displayClass.getCreateGameplayEventOnAbilityTrigger = getCreateGameplayEventOnAbilityTrigger
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventsOnAbilityTriggerAbilityPrefabTargets> getCreateGameplayEventOnAbilityTriggerAbilityPrefabTargets = this.getCreateGameplayEventOnAbilityTriggerAbilityPrefabTargets
		displayClass.getCreateGameplayEventOnAbilityTriggerAbilityPrefabTargets = getCreateGameplayEventOnAbilityTriggerAbilityPrefabTargets
		displayClass. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse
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

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000129E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse <>c__DisplayClass_CreateEventOnAbilityUse = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse>()
		return


