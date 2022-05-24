Type: <>c__DisplayClass_ForceCastOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& owner)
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
		            ulong local19 = 0

		            [instruction error - managed method being called is null]

		            if (constant31 != 2)

		                if (constant31 == 1)
		                else
		                    Unity.Entities.Entity target = gameplayEvent.Target
		                endif
                        

		                System.Boolean boolean3 = .HasComponent(target) //(Entity entity)

		                if (boolean3 == False)
                            goto INSN_1821C4EDF
                        endif

		                System.Boolean boolean4 = .HasComponent(target) //(Entity entity)

		                if (boolean4 == False)
                            goto INSN_1821C4ED8
                        endif
		                  = boolean4.
		                this.getAbilityGroupSlotBuffer = constant44
		                  = boolean4.
		                this.getAbilityGroupSlotBuffer = 
		                  = boolean4.
		                this.getAbilityGroupSlotBuffer = constant44
		                  = boolean4.
		                this.getAbilityGroupSlotBuffer = 
		                  = boolean4.
		                this.getAbilityGroupSlotBuffer = constant44
		                  = boolean4.
		                this.getAbilityGroupSlotBuffer = 
		                  = boolean4.
		                this.getAbilityGroupSlotBuffer = constant44
		                  = boolean4.
		                this.getAbilityGroupSlotBuffer = 
		                  = boolean4.
		                  = boolean4.
		                this.getAbilityGroupSlotBuffer = constant44
		                this.getAbilityGroupSlotBuffer = 
		                this.getAbilityGroupSlotBuffer = boolean4
		                  = boolean4.
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant46
		                  = boolean4.
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = 
		                  = boolean4.
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant46
		                  = boolean4.
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = 
		                  = boolean4.
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant46
		                  = boolean4.
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = 
		                  = boolean4.
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant46
		                  = boolean4.
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = 
		                  = boolean4.
		                  = boolean4.
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant46
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = 
		                this._ComponentDataFromEntity_AbilityBar_Shared_0 = boolean4
		                  = this.

		                System.Boolean boolean5 = ProjectM.AbilityUtilitiesServer.TryGetAbilityGroupState()

		                if (boolean5 != False)
                            goto INSN_1821C4ED8
                        endif

		                .Add()

		                INSN_1821C4ED8:

		                INSN_1821C4EDF:

		                Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		            endif
                    
		            local8 += 1

		            System.Int32 length2 = .Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.ForceCastOnGameplayEvent> getForceCastOnGameplayEvent = displayClass.getForceCastOnGameplayEvent
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getForceCastOnGameplayEvent = getForceCastOnGameplayEvent
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = displayClass.getEventIdMappings
		this.getEventIdMappings = getEventIdMappings
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlotBuffer = displayClass.getAbilityGroupSlotBuffer
		this.getAbilityGroupSlotBuffer = getAbilityGroupSlotBuffer
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getAbilityGroupSlot.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot = displayClass.getAbilityGroupSlot
		this.getAbilityGroupSlot = getAbilityGroupSlot
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/InstantiateAbilityForCharacter> abilitiesNeededToInstantiate = displayClass.abilitiesNeededToInstantiate
		this.getAbilityGroupSlot.m_Cache = m_Cache
		this.abilitiesNeededToInstantiate = abilitiesNeededToInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getForceCastOnGameplayEvent = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.GameplayEventIdMapping> getEventIdMappings = this.getEventIdMappings
		displayClass.getEventIdMappings = getEventIdMappings
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlotBuffer = this.getAbilityGroupSlotBuffer
		displayClass.getAbilityGroupSlotBuffer = getAbilityGroupSlotBuffer
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getAbilityGroupSlot.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot = this.getAbilityGroupSlot
		displayClass.getAbilityGroupSlot = getAbilityGroupSlot
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/InstantiateAbilityForCharacter> abilitiesNeededToInstantiate = this.abilitiesNeededToInstantiate
		displayClass.getAbilityGroupSlot.m_Cache = m_Cache
		displayClass.abilitiesNeededToInstantiate = abilitiesNeededToInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GameplayEvent gameplayEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant9
		this._ComponentDataFromEntity_AbilityBar_Shared_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001337$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent <>c__DisplayClass_ForceCastOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent>()
		return


