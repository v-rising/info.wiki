Type: <>c__DisplayClass_Remove


	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_Remove
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>& alertBuffer, ProjectM.AggroConsumer& aggroConsumer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>& aggroBuffer)

		System.Int32 length = .Length

		System.Int32 length2 = alertBuffer.Length
		ulong local7 = 0

		T item = .Item
		  = .

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)

		        T item2 = .Item
		          = .

		        System.Boolean boolean3 = ProjectM.AggroUtility.TooFarFromPreCombatPosition()

		        if (boolean3 == False)

		            T item3 = .Item

		            System.Boolean boolean4 = ProjectM.ModifiableBool.op_Implicit()

		            if (boolean4 != False)

		                if (local7 < )

		                    System.Boolean boolean5 = .HasComponent()

		                    if (boolean5 == False)
                                goto INSN_182289D1D
                            endif
		                endif
                        

		                alertBuffer.RemoveAt(length2) //(Int32 index)

		                INSN_182289D1D:
		                return

		                alertBuffer.Clear()



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_Remove
	System.Void ReadFromDisplayClass(ProjectM.AlertSystem/<>c__DisplayClass0_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_Remove
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_Remove/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.AggroBuffer> runtime_aggroBuffer = runtimes.runtime_aggroBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_Remove
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_Remove/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.AggroConsumer aggroConsumer = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_Remove
	System.Void ScheduleTimeInitialize(ProjectM.AlertSystem componentSystem, ProjectM.AlertSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AlertSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Aggroable>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Aggroable_0 = constant15
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Disabled> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Entities.Disabled>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Disabled_1 = constant19
		this._ComponentDataFromEntity_Disabled_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Translation_2 = constant23
		this._ComponentDataFromEntity_Translation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Dead_3 = constant25
		this._ComponentDataFromEntity_Dead_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()


