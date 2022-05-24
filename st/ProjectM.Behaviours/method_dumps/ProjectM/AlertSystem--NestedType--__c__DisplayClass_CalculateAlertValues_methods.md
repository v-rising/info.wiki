Type: <>c__DisplayClass_CalculateAlertValues


	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_CalculateAlertValues
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> alertBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> aggroBuffer, ProjectM.AggroConsumer& aggroConsumer, ProjectM.GainAlertByVicinity& gainAlertByVicinity, ProjectM.AlertModifiers& alertModifiers, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local8 = 0

		System.Int32 length = aggroBuffer.Length
		ulong local11 = 0

		System.Int32 length2 = alertBuffer.Length

		if (length2 > 0)

		    ProjectM.AlertBuffer item = alertBuffer.Item
		    System.Single value = item.Value

		    ProjectM.AlertBuffer item2 = alertBuffer.Item

		    ProjectM.AlertBuffer item3 = alertBuffer.Item
		      = item3.

		    ProjectM.AlertBuffer item4 = alertBuffer.Item
		    System.Single value2 = item4.Value

		    System.Boolean isInRange = ProjectM.AlertSystem.IsInRange()

		    if (isInRange == False)
		        System.Single local23 =  * aggroConsumer.AlertDecayPerSecond
		    else
		          =  * .
		    endif
            

		    alertBuffer.set_Item()
		    local11 += 1

		    System.Int32 length3 = alertBuffer.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_CalculateAlertValues
	System.Void ReadFromDisplayClass(ProjectM.AlertSystem/<>c__DisplayClass0_0& displayClass)
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_CalculateAlertValues
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 88 = 88
		firstEntityIndex = chunkIndex

		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_CalculateAlertValues/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.AggroConsumer> runtime_aggroConsumer = runtimes.runtime_aggroConsumer
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.AlertModifiers> runtime_alertModifiers = runtimes.runtime_alertModifiers
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_CalculateAlertValues
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_CalculateAlertValues/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    ProjectM.AggroConsumer aggroConsumer = .For(local5) //(Int32 i)

		    ProjectM.GainAlertByVicinity gainAlertByVicinity = .For(local5) //(Int32 i)

		    ProjectM.AlertModifiers alertModifiers = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_CalculateAlertValues
	System.Void ScheduleTimeInitialize(ProjectM.AlertSystem componentSystem, ProjectM.AlertSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AlertSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Aggroable>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Aggroable_0 = constant13
		this._ComponentDataFromEntity_Aggroable_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Translation_1 = constant15
		this._ComponentDataFromEntity_Translation_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()


