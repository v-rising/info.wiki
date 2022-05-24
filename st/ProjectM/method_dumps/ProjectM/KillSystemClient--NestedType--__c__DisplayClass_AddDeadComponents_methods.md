Type: <>c__DisplayClass_AddDeadComponents


	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Health& health, ProjectM.HealthConstants& healthConstants)

		if (health.IsDead != False)
		    ulong local4 = 0
		    System.Boolean local5 = healthConstants.DestroyOnDeath == local4

		    this.AddComponent<ProjectM.Dead>(entity, local4) //(Entity e, T component)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents
	System.Void ReadFromDisplayClass(ProjectM.KillSystemClient/<>c__DisplayClass0_0& displayClass)
		this.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents
	System.Void WriteToDisplayClass(ProjectM.KillSystemClient/<>c__DisplayClass0_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Health health = .For(local5) //(Int32 i)

		    ProjectM.HealthConstants healthConstants = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents
	System.Void ScheduleTimeInitialize(ProjectM.KillSystemClient componentSystem, ProjectM.KillSystemClient/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(KillSystemClient componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents/ProjectM.RunWithoutJobSystem_000008C7$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents <>c__DisplayClass_AddDeadComponents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.KillSystemClient/ProjectM.<>c__DisplayClass_AddDeadComponents>()
		return


