Type: <>c__DisplayClass_ClearOnReturn


	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn
	System.Void OriginalLambdaBody(ProjectM.Behaviours.BehaviourTreeStateChangedEvent& evt)
		ulong local2 = 0

		if (evt.NewState == 64)

		    System.Boolean boolean = this.HasComponent()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        .Clear()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn
	System.Void ReadFromDisplayClass(ProjectM.CastHistorySystem/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.CastHistoryBufferElement> getCastHistoryBuffer = displayClass.getCastHistoryBuffer
		  = displayClass.
		this.getCastHistoryBuffer = getCastHistoryBuffer
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn
	System.Void WriteToDisplayClass(ProjectM.CastHistorySystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getCastHistoryBuffer = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Behaviours.BehaviourTreeStateChangedEvent behaviourTreeStateChangedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn
	System.Void ScheduleTimeInitialize(ProjectM.CastHistorySystem componentSystem, ProjectM.CastHistorySystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastHistorySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn/ProjectM.RunWithoutJobSystem_000005C2$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn <>c__DisplayClass_ClearOnReturn = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn>()
		return


