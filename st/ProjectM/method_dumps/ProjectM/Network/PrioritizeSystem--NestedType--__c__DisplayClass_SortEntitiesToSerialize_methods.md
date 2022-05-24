Type: <>c__DisplayClass_SortEntitiesToSerialize


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_SortEntitiesToSerialize
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Network.PriorityEntitiesToSerializeBuffer> priorityEntitiesToSerializeBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.PanicEntitiesToSerializeBuffer> panicEntitiesToSerializeBuffer)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		Unity.Collections.NativeSortExtension.Sort<ProjectM.Network.PanicEntitiesToSerializeBuffer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_SortEntitiesToSerialize
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_SortEntitiesToSerialize/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_SortEntitiesToSerialize
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_SortEntitiesToSerialize/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_SortEntitiesToSerialize
	System.Void ScheduleTimeInitialize(ProjectM.Network.PrioritizeSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(PrioritizeSystem componentSystem)
		return


