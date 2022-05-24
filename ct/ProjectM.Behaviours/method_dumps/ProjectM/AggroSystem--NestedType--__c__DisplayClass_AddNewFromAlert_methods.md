Type: <>c__DisplayClass_AddNewFromAlert


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromAlert
	System.Void OriginalLambdaBody(ProjectM.AggroConsumer& consumer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>& aggroBuffer, ProjectM.GainAggroByAlert& gainAggroByAlert, Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>& alertBuffer)

		System.Int32 length = .Length

		if (length != 0)

		    T item = .Item
		      = .

		    if (local8 > constant12)

		        System.Int32 int32 = ProjectM.AggroUtility.Add()
		        consumer.AggroReason = 0
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromAlert
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromAlert/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.GainAggroByAlert> runtime_gainAggroByAlert = runtimes.runtime_gainAggroByAlert
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromAlert
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromAlert/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AggroConsumer aggroConsumer = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.GainAggroByAlert gainAggroByAlert = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromAlert
	System.Void ScheduleTimeInitialize(ProjectM.AggroSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(AggroSystem componentSystem)
		return


