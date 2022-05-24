Type: <>c__DisplayClass_SalvageJob


	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ClientSalvageEvent& salvageEvent, ProjectM.Network.FromCharacter& fromCharacter)

		this.DestroyEntity(entity) //(Entity e)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob
	System.Void ReadFromDisplayClass(ProjectM.SalvageSystem_Server/<>c__DisplayClass5_0& displayClass)
		this.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob
	System.Void WriteToDisplayClass(ProjectM.SalvageSystem_Server/<>c__DisplayClass5_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ClientSalvageEvent clientSalvageEvent = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob
	System.Void ScheduleTimeInitialize(ProjectM.SalvageSystem_Server componentSystem, ProjectM.SalvageSystem_Server/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SalvageSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob/ProjectM.RunWithoutJobSystem_00001036$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob <>c__DisplayClass_SalvageJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SalvageSystem_Server/ProjectM.<>c__DisplayClass_SalvageJob>()
		return


