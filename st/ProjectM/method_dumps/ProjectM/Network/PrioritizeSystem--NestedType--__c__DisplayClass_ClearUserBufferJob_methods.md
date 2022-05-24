Type: <>c__DisplayClass_ClearUserBufferJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_ClearUserBufferJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Network.PriorityEntitiesToSerializeBuffer> priorityEntitiesToSerializeBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.PanicEntitiesToSerializeBuffer> panicEntitiesToSerializeBuffer)

		priorityEntitiesToSerializeBuffer.Clear()

		panicEntitiesToSerializeBuffer.Clear()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_ClearUserBufferJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_ClearUserBufferJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Network.PanicEntitiesToSerializeBuffer> runtime_panicEntitiesToSerializeBuffer = runtimes.runtime_panicEntitiesToSerializeBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_ClearUserBufferJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_ClearUserBufferJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_ClearUserBufferJob
	System.Void ScheduleTimeInitialize(ProjectM.Network.PrioritizeSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(PrioritizeSystem componentSystem)
		return


