Type: <>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast


	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast
	System.Void OriginalLambdaBody(ProjectM.AbilityCastEndedEvent& abilityCastEndedEvent)

		ProjectM.ChangeKnockbackResistanceDuringCast_Shared.DisableModification()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast
	System.Void ReadFromDisplayClass(ProjectM.ChangeKnockbackResistanceDuringCast_Shared/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast
	System.Void WriteToDisplayClass(ProjectM.ChangeKnockbackResistanceDuringCast_Shared/<>c__DisplayClass2_0& displayClass)
		displayClass.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastEndedEvent abilityCastEndedEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(abilityCastEndedEvent) //(AbilityCastEndedEvent& abilityCastEndedEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast
	System.Void ScheduleTimeInitialize(ProjectM.ChangeKnockbackResistanceDuringCast_Shared componentSystem, ProjectM.ChangeKnockbackResistanceDuringCast_Shared/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ChangeKnockbackResistanceDuringCast_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast/ProjectM.RunWithoutJobSystem_000002A1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast <>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast>()
		return


