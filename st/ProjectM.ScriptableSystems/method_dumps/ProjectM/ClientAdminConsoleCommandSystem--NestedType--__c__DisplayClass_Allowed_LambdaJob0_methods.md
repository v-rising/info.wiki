Type: <>c__DisplayClass_Allowed_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.User& user)
		System.Boolean isAdmin = user.IsAdmin
		this.isAdmin = isAdmin
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass7_0& displayClass)
		this.isAdmin = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.isAdmin = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.User user = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(user) //(User& user)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientAdminConsoleCommandSystem componentSystem, ProjectM.ClientAdminConsoleCommandSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientAdminConsoleCommandSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0/ProjectM.RunWithoutJobSystem_00000035$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0 <>c__DisplayClass_Allowed_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ClientAdminConsoleCommandSystem/ProjectM.<>c__DisplayClass_Allowed_LambdaJob0>()
		return


