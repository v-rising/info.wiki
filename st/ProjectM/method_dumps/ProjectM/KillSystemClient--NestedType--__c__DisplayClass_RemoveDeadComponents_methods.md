Type: <>c__DisplayClass_RemoveDeadComponents


	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Health& health)

		if (health.IsDead == False)

		    this.RemoveComponent<ProjectM.Dead>(entity) //(Entity e)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents
	System.Void ReadFromDisplayClass(ProjectM.KillSystemClient/<>c__DisplayClass0_0& displayClass)
		this.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents
	System.Void WriteToDisplayClass(ProjectM.KillSystemClient/<>c__DisplayClass0_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Health health = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents
	System.Void ScheduleTimeInitialize(ProjectM.KillSystemClient componentSystem, ProjectM.KillSystemClient/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(KillSystemClient componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents/ProjectM.RunWithoutJobSystem_000008D0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents <>c__DisplayClass_RemoveDeadComponents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_RemoveDeadComponents>()
		return


