Type: <>c__DisplayClass_RemoveModificationOnDestroy


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy
	System.Void OriginalLambdaBody(Unity.Entities.Entity abiltiyEntity, ProjectM.EntityOwner& entityOwner)

		ProjectM.AbilityDisableHeightCorrectionSystem_Shared.DisableModification()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy
	System.Void ReadFromDisplayClass(ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/<>c__DisplayClass0_0& displayClass)
		this.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy
	System.Void WriteToDisplayClass(ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/<>c__DisplayClass0_0& displayClass)
		displayClass.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy
	System.Void ScheduleTimeInitialize(ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy componentSystem, ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityDisableHeightCorrectionSystem_OnDestroy componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy/ProjectM.RunWithoutJobSystem_000001F3$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy <>c__DisplayClass_RemoveModificationOnDestroy = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy>()
		return


