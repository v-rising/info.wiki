Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Network.OnlySyncToUserBuffer>& syncToUserBuffers)

		syncToUserBuffers.Clear()
		ulong local2 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    Unity.Entities.Entity item = this.Item

		    System.Int32 int32 = syncToUserBuffers.Add(item) //(T elem)
		    local2 += 1

		    System.Int32 length2 = this.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.Shared.RelicBoundMapIconSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> usersWithRelicRadar = displayClass.usersWithRelicRadar
		this.usersWithRelicRadar = usersWithRelicRadar
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.Shared.RelicBoundMapIconSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.usersWithRelicRadar = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.Shared.RelicBoundMapIconSystem componentSystem, ProjectM.Shared.RelicBoundMapIconSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RelicBoundMapIconSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2/ProjectM.Shared.RunWithoutJobSystem_00000F11$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.RelicBoundMapIconSystem/ProjectM.Shared.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


