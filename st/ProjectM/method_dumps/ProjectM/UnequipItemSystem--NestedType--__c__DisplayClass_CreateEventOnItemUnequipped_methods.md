Type: <>c__DisplayClass_CreateEventOnItemUnequipped


	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnItemEquipped>& createGameplayEventOnItemEquipped)
		ulong local3 = 0
		ulong local4 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    Unity.Entities.Entity item = this.Item

		    System.Boolean boolean = .HasComponent(item) //(Entity entity)

		    if (boolean != False)

		        T item2 = .Item

		        T item3 = .Item

		        System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.EntityOwner item4 = .Item
		        endif
                
		        ulong local13 = 0

		        System.Int32 length2 = .Length

		        if (length2 <= 0)
                    goto INSN_1847CCB44
                endif

		        T item5 = .Item

		        if (constant36 == 0)
                    goto INSN_1847CCB19
                endif

		        if (constant36 == 10)
                    goto INSN_1847CC8D3
                endif

		        INSN_1847CC8D3:

		        System.Boolean boolean3 = .HasComponent(item) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_1847CC901
                endif

		        ProjectM.EntityOwner item6 = .Item

		        INSN_1847CC901:

		        System.Boolean boolean4 = .CheckConditionGroup()

		        if (boolean4 == False)
                    goto INSN_1847CCB19
                endif

		        if (boolean4 == False)
                    goto INSN_1847CC9FB
                endif

		        if (boolean4 == True)
                    goto INSN_1847CC9B8
                endif

		        if (boolean4 == True)
                    goto INSN_1847CC95B
                endif

		        if (boolean4 != True)
                    goto INSN_1847CCA51
                endif

		        INSN_1847CC95B:

		        System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_1847CCB19
                endif

		        T item7 = .Item

		        [instruction error - managed method being called is null]

		        if (item7 == 0)
                    goto INSN_1847CCA51
                endif

		        INSN_1847CC9B8:

		        System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_1847CCB19
                endif

		        ProjectM.EntityOwner item8 = .Item

		        [instruction error - managed method being called is null]

		        if (item8 == 0)
                    goto INSN_1847CCA51
                endif

		        INSN_1847CC9FB:

		        System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		        if (boolean7 == False)
                    goto INSN_1847CCB19
                endif

		        T item9 = .Item

		        [instruction error - managed method being called is null]

		        if (item9 != 0)
                    goto INSN_1847CCB19
                endif

		        INSN_1847CCA51:

		        T item10 = .Item
		          = .

		        T item11 = .Item

		        ProjectM.GameplayEvent.Create()

		        INSN_1847CCB19:
		        local13 += 1

		        System.Int32 length3 = .Length

		        INSN_1847CCB44:
		    endif
            
		    local4 += 1

		    System.Int32 length4 = this.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped
	System.Void ReadFromDisplayClass(ProjectM.UnequipItemSystem/<>c__DisplayClass11_0& displayClass)
		this.handledEvents = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped
	System.Void WriteToDisplayClass(ProjectM.UnequipItemSystem/<>c__DisplayClass11_0& displayClass)
		displayClass.handledEvents = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped
	System.Void ScheduleTimeInitialize(ProjectM.UnequipItemSystem componentSystem, ProjectM.UnequipItemSystem/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UnequipItemSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.UnequipItemEvent> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.UnequipItemEvent>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_UnequipItemEvent_0 = constant18
		this._ComponentDataFromEntity_UnequipItemEvent_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.FromCharacter> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.FromCharacter>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_FromCharacter_1 = constant22
		this._ComponentDataFromEntity_FromCharacter_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_EntityOwner_2 = constant26
		this._ComponentDataFromEntity_EntityOwner_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Buff_3 = constant30
		this._ComponentDataFromEntity_Buff_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_SpellTarget_4 = constant34
		this._ComponentDataFromEntity_SpellTarget_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity6 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Translation_5 = constant38
		this._ComponentDataFromEntity_Translation_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity7 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_Rotation_6 = constant40
		this._ComponentDataFromEntity_Rotation_6.m_Cache = m_Cache7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped <>c__DisplayClass_CreateEventOnItemUnequipped = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemUnequipped>()
		return


