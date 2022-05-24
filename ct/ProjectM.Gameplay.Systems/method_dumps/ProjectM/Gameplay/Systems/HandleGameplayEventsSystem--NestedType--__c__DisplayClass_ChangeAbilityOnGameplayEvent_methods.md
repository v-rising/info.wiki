Type: <>c__DisplayClass_ChangeAbilityOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent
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
		            Unity.Entities.Entity target = gameplayEvent.Target

		            T item5 = .Item

		            if (item5 == 1)
		            endif
                    

		            System.Boolean boolean3 = .HasComponent(target) //(Entity entity)

		            if (boolean3 == False)
                        goto INSN_1821BEFCF
                    endif

		            Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		            T item7 = .Item

		            T item8 = .Item
		            ulong local26 = 0
		              = .

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item8 != 0)
                        goto INSN_1821BEF4E
                    endif

		            T item9 = local26.Item
		              = .
		              = .

		            T item10 = .Item

		            T item11 = .Item

		            .set_Item()

		            T item12 = .Item

		            Unity.Entities.DynamicBuffer`1<T> item13 = .Item

		            .Set()

		            .AddComponent<ProjectM.AbilityGroupSlot/DirtyTag>()

		            .set_Item()

		            INSN_1821BEF4E:

		            T item14 = .Item

		            System.String string = System.String.Format()

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        local8 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.ChangeAbilityOnGameplayEvent> getChangeAbilityOnGameplayEvent = displayClass.getChangeAbilityOnGameplayEvent
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getChangeAbilityOnGameplayEvent = getChangeAbilityOnGameplayEvent
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getChangeAbilityOnGameplayEvent = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant14
		this._ComponentDataFromEntity_AbilityBar_Shared_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AbilityGroupSlotBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AbilityGroupSlotBuffer_1 = constant17
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AbilityGroupSlot>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AbilityGroupSlot_2 = constant20
		this._ComponentDataFromEntity_AbilityGroupSlot_2.m_Cache = m_Cache2

		Unity.Entities.BufferFromEntity`1<ProjectM.PrefabGUIDModificationBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.PrefabGUIDModificationBuffer>()
		  = bufferFromEntity2.
		this._BufferFromEntity_PrefabGUIDModificationBuffer_3 = constant22
		this. = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000131C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent <>c__DisplayClass_ChangeAbilityOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent>()
		return


