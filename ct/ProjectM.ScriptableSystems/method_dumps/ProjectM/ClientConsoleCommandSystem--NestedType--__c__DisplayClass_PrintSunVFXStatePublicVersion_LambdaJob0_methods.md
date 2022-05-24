Type: <>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.LocalCharacter& localCharacter)

		if (constant1 == 0)
		    this.localPlayer = entity
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass22_0& displayClass)
		this.foundLocalPlayer = constant1
		Unity.Entities.Entity localPlayer = displayClass.localPlayer
		this.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass22_0& displayClass)
		displayClass.foundLocalPlayer = constant1
		Unity.Entities.Entity localPlayer = this.localPlayer
		displayClass.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.LocalCharacter localCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientConsoleCommandSystem componentSystem, ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass22_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientConsoleCommandSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass22_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0/ProjectM.RunWithoutJobSystem_000000C5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0 <>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintSunVFXStatePublicVersion_LambdaJob0>()
		return


