Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.EditableTileModel& editableTileModel, ProjectM.IsEditingTileModel& isEditingTileModel)

		System.Boolean boolean = editableTileModel.TryGetSyncedEntity()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        this.currentlyMovingTileModel = entity
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ShowBuildGridSystem/<>c__DisplayClass8_0& displayClass)
		this.localCharacter = constant1
		Unity.Entities.Entity currentlyMovingTileModel = displayClass.currentlyMovingTileModel
		this.currentlyMovingTileModel = currentlyMovingTileModel
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ShowBuildGridSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.localCharacter = constant1
		Unity.Entities.Entity currentlyMovingTileModel = this.currentlyMovingTileModel
		displayClass.currentlyMovingTileModel = currentlyMovingTileModel
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.EditableTileModel editableTileModel = .For(local5) //(Int32 i)

		    ProjectM.IsEditingTileModel isEditingTileModel = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ShowBuildGridSystem componentSystem, ProjectM.ShowBuildGridSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowBuildGridSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000194E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ShowBuildGridSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


