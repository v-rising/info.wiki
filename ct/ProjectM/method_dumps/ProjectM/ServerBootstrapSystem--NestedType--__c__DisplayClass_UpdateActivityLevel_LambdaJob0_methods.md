Type: <>c__DisplayClass_UpdateActivityLevel_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Terrain.CurrentWorldRegion& currentWorldRegion, ProjectM.Network.User& user)
		System.Boolean isConnected = user.IsConnected

		if (isConnected != False)

		    if (isConnected != False)

		        if (constant4 == 2)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass79_0& displayClass)
		this.minTicks = constant1
		System.Int32 activeUsers = displayClass.activeUsers
		this.activeUsers = activeUsers
		System.Int32 usersInStartCave = displayClass.usersInStartCave
		this.usersInStartCave = usersInStartCave
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass79_0& displayClass)
		displayClass.minTicks = constant1
		System.Int32 activeUsers = this.activeUsers
		displayClass.activeUsers = activeUsers
		System.Int32 usersInStartCave = this.usersInStartCave
		displayClass.usersInStartCave = usersInStartCave
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Terrain.CurrentWorldRegion currentWorldRegion = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(currentWorldRegion, user) //(CurrentWorldRegion& currentWorldRegion, User& user)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServerBootstrapSystem componentSystem, ProjectM.ServerBootstrapSystem/<>c__DisplayClass79_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServerBootstrapSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass79_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0/ProjectM.RunWithoutJobSystem_0000036F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0 <>c__DisplayClass_UpdateActivityLevel_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0>()
		return


