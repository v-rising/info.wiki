Type: <>c__DisplayClass_Remove


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_Remove
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>& aggroBuffer, ProjectM.AggroConsumer& aggroConsumer)
		ulong local3 = 0

		System.Int32 length = aggroBuffer.Length
		ulong local5 = 0
		ulong local6 = 0

		T item = aggroBuffer.Item
		  = .
		  = .
		  = .

		System.Boolean boolean = .HasComponent()

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent(local3) //(Entity entity)

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent(local3) //(Entity entity)

		        if (boolean3 == False)

		            T item2 = .Item
		            ulong local15 = 0
		              = .

		            System.Boolean boolean4 = ProjectM.AggroUtility.TooFarFromPreCombatPosition()

		            if (boolean4 == False)

		                System.Single value = .Value

		                if (boolean4 == False)
		                else

		                    if (value <= local6)

		                        if (value <= local6)
                                    goto INSN_182289A6D
                                endif
		                        aggroConsumer.DeaggroReason = 1
		                    else
		                    endif
                            

		                    aggroBuffer.set_Item(length, local15) //(Int32 index, T value)
		                else
		                    aggroConsumer.DeaggroReason = 2
		                else
		                    aggroConsumer.DeaggroReason = local5
		                endif
                        

		                aggroBuffer.RemoveAt(length) //(Int32 index)
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_Remove
	System.Void ReadFromDisplayClass(ProjectM.AggroSystem/<>c__DisplayClass4_0& displayClass)
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_Remove
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_Remove/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_Remove
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_Remove/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.AggroConsumer aggroConsumer = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_Remove
	System.Void ScheduleTimeInitialize(ProjectM.AggroSystem componentSystem, ProjectM.AggroSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AggroSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Dead_0 = constant15
		this._ComponentDataFromEntity_Dead_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Aggroable>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Aggroable_1 = constant19
		this._ComponentDataFromEntity_Aggroable_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Disabled> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Entities.Disabled>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Disabled_2 = constant23
		this._ComponentDataFromEntity_Disabled_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Translation_3 = constant25
		this._ComponentDataFromEntity_Translation_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()


