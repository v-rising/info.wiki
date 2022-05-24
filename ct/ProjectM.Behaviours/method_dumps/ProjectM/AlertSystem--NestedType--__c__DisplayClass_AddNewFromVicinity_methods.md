Type: <>c__DisplayClass_AddNewFromVicinity


	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>& alertBuffer, ProjectM.GainAlertByVicinity& gainAlertByVicinity, ProjectM.AggroConsumer& consumer, Unity.Transforms.Rotation& rotation, Unity.Entities.DynamicBuffer`1<ProjectM.AggroCandidateBufferElement>& aggroCandidateBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>& aggroBuffer)
		ulong local8 = 0

		System.Int32 length = .Length

		if (length != 0)

		    T item = .Item
		    ulong local12 = 0
		      = .

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        T item2 = .Item

		        System.Boolean boolean = ProjectM.AggroUtility.Contains()

		        if (boolean == False)

		            T item3 = .Item
		              = .

		            System.Boolean isInRange = ProjectM.AlertSystem.IsInRange()

		            if (isInRange != False)

		                ProjectM.AggroUtility.AddAssumeNew()
		            endif
                    
		            local12 += 1

		            System.Int32 length3 = .Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
	System.Void ReadFromDisplayClass(ProjectM.AlertSystem/<>c__DisplayClass0_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 104 = 104
		firstEntityIndex = chunkIndex

		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.GainAlertByVicinity> runtime_gainAlertByVicinity = runtimes.runtime_gainAlertByVicinity
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.AggroBuffer> runtime_aggroBuffer = runtimes.runtime_aggroBuffer
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.GainAlertByVicinity gainAlertByVicinity = .For(local5) //(Int32 i)

		    ProjectM.AggroConsumer aggroConsumer = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer3 = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
	System.Void ScheduleTimeInitialize(ProjectM.AlertSystem componentSystem, ProjectM.AlertSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AlertSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant13
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Aggroable>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Aggroable_1 = constant15
		this._ComponentDataFromEntity_Aggroable_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()


