Type: <>c__DisplayClass_SortAndSetTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget
	System.Void OriginalLambdaBody(ProjectM.AggroConsumer& consumer, Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>& alertBuffer)

		System.Int32 length = alertBuffer.Length

		if (length != 0)
		    ProjectM.ModifiableBool active = consumer.Active

		    System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(active) //(ModifiableBool e)

		    if (boolean != False)

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		        Unity.Collections.NativeSortExtension.Sort<ProjectM.AlertBuffer, ProjectM.AlertBufferComparer>()

		        T item = .Item
		    else
		        ulong local12 = 0

		        [instruction error - managed method being called is null]
		    endif
            

		    [instruction error - managed method being called is null]
		      = length.
		    consumer.AlertTarget._Entity.Version = length
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    ProjectM.AggroConsumer aggroConsumer = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget
	System.Void ScheduleTimeInitialize(ProjectM.AlertSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(AlertSystem componentSystem)
		return


