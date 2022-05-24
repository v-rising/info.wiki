Type: <>c__DisplayClass_ClearCharacterHudProgressBarData


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.CharacterHudProgressBar& characterHudProgressBar)

		characterHudProgressBar.Clear()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.CharacterHudProgressBar characterHudProgressBar = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData
	System.Void ScheduleTimeInitialize(ProjectM.UI.CharacterHudProgressBarSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(CharacterHudProgressBarSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData/ProjectM.UI.RunWithoutJobSystem_000003EB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData <>c__DisplayClass_ClearCharacterHudProgressBarData = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData>()
		return


