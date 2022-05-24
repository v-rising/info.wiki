Type: <>c__DisplayClass_LeaveClan_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Team& team)
		  = team.
		this.localPlayerTeam = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass40_0& displayClass)
		  = displayClass.
		this.localPlayerTeam = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass40_0& displayClass)
		  = this.
		displayClass.localPlayerTeam = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Team team = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientConsoleCommandSystem componentSystem, ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass40_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientConsoleCommandSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass40_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0/ProjectM.RunWithoutJobSystem_000000F7$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0 <>c__DisplayClass_LeaveClan_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_LeaveClan_LambdaJob0>()
		return


