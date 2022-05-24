Type: <>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop
	System.Void OriginalLambdaBody(ProjectM.AbilityCastEndedEvent& castEndedEvent)

		ProjectM.AbilityDisableHeightCorrectionSystem_Shared.DisableModification()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop
	System.Void ReadFromDisplayClass(ProjectM.AbilityDisableHeightCorrectionSystem_Shared/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop
	System.Void WriteToDisplayClass(ProjectM.AbilityDisableHeightCorrectionSystem_Shared/<>c__DisplayClass2_0& displayClass)
		displayClass.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastEndedEvent abilityCastEndedEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(abilityCastEndedEvent) //(AbilityCastEndedEvent& castEndedEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop
	System.Void ScheduleTimeInitialize(ProjectM.AbilityDisableHeightCorrectionSystem_Shared componentSystem, ProjectM.AbilityDisableHeightCorrectionSystem_Shared/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityDisableHeightCorrectionSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop/ProjectM.RunWithoutJobSystem_000001E4$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop <>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop>()
		return


