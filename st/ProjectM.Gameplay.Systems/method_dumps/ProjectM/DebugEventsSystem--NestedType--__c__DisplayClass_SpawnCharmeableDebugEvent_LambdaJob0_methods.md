Type: <>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user, ProjectM.Team& team, ProjectM.Controller& controller)

		if (constant2 == constant1)
		    this.characterEntity = entity
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass35_0& displayClass)
		this.fromUserIndex = constant1
		Unity.Entities.Entity characterEntity = displayClass.characterEntity
		this.characterEntity = characterEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass35_0& displayClass)
		displayClass.fromUserIndex = constant1
		Unity.Entities.Entity characterEntity = this.characterEntity
		displayClass.characterEntity = characterEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Team> runtime_team = runtimes.runtime_team
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    ProjectM.Team team = .For(local5) //(Int32 i)

		    ProjectM.Controller controller = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass35_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DebugEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass35_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0/ProjectM.RunWithoutJobSystem_000006ED$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0 <>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SpawnCharmeableDebugEvent_LambdaJob0>()
		return


