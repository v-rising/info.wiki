Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Mountable& mountable)
		System.Single single = mountable.AccelerationRange.y
		mountable.Acceleration = single
		System.Single single2 = mountable.MaxSpeedRange.y
		this.random = constant1
		mountable.MaxSpeed = single2
		System.Single single3 = mountable.RotationSpeedRange.y
		mountable.RotationSpeed = single3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.MountStatsSpawnSystem_Server/<>c__DisplayClass0_0& displayClass)
		this.random = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.MountStatsSpawnSystem_Server/<>c__DisplayClass0_0& displayClass)
		displayClass.random = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Mountable mountable = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(mountable) //(Mountable& mountable)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.MountStatsSpawnSystem_Server componentSystem, ProjectM.MountStatsSpawnSystem_Server/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MountStatsSpawnSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000BEA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MountStatsSpawnSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


