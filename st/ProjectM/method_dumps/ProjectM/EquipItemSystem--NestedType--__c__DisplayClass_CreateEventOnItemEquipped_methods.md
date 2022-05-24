Type: <>c__DisplayClass_CreateEventOnItemEquipped


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped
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
		          = .

		        System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.EntityOwner item4 = .Item
		        endif
                
		        ulong local13 = 0

		        System.Int32 length2 = .Length

		        if (length2 <= 0)
                    goto INSN_184751A0F
                endif

		        T item5 = .Item

		        if (constant32 == 10)
                    goto INSN_18475179C
                endif

		        INSN_18475179C:

		        System.Boolean boolean3 = .HasComponent(item) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_1847517CA
                endif

		        ProjectM.EntityOwner item6 = .Item

		        INSN_1847517CA:

		        System.Boolean boolean4 = .CheckConditionGroup()

		        if (boolean4 == False)
                    goto INSN_1847519E4
                endif

		        if (boolean4 == False)
                    goto INSN_1847518C4
                endif

		        if (boolean4 == True)
                    goto INSN_184751881
                endif

		        if (boolean4 == True)
                    goto INSN_184751824
                endif

		        if (boolean4 != True)
                    goto INSN_18475191A
                endif

		        INSN_184751824:

		        System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_1847519E4
                endif

		        T item7 = .Item

		        [instruction error - managed method being called is null]

		        if (item7 == 0)
                    goto INSN_18475191A
                endif

		        INSN_184751881:

		        System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_1847519E4
                endif

		        ProjectM.EntityOwner item8 = .Item

		        [instruction error - managed method being called is null]

		        if (item8 == 0)
                    goto INSN_18475191A
                endif

		        INSN_1847518C4:

		        System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		        if (boolean7 == False)
                    goto INSN_1847519E4
                endif

		        T item9 = .Item

		        [instruction error - managed method being called is null]

		        if (item9 != 0)
                    goto INSN_1847519E4
                endif

		        INSN_18475191A:

		        T item10 = .Item
		          = .

		        T item11 = .Item

		        ProjectM.GameplayEvent.Create()

		        INSN_1847519E4:
		        local13 += 1

		        System.Int32 length3 = .Length

		        INSN_184751A0F:
		    endif
            
		    local4 += 1

		    System.Int32 length4 = this.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped
	System.Void ReadFromDisplayClass(ProjectM.EquipItemSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> handledEvents = displayClass.handledEvents
		this.handledEvents = handledEvents
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped
	System.Void WriteToDisplayClass(ProjectM.EquipItemSystem/<>c__DisplayClass10_0& displayClass)
		displayClass.handledEvents = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped
	System.Void ScheduleTimeInitialize(ProjectM.EquipItemSystem componentSystem, ProjectM.EquipItemSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(EquipItemSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ItemEquipEventData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ItemEquipEventData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ItemEquipEventData_0 = constant17
		this._ComponentDataFromEntity_ItemEquipEventData_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_EntityOwner_1 = constant21
		this._ComponentDataFromEntity_EntityOwner_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Buff_2 = constant25
		this._ComponentDataFromEntity_Buff_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_SpellTarget_3 = constant29
		this._ComponentDataFromEntity_SpellTarget_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Translation_4 = constant33
		this._ComponentDataFromEntity_Translation_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity6 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Rotation_5 = constant35
		this._ComponentDataFromEntity_Rotation_5.m_Cache = m_Cache6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped <>c__DisplayClass_CreateEventOnItemEquipped = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_CreateEventOnItemEquipped>()
		return


