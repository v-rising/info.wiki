Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.UI.BuildMenuWallpaperOperation& operation, Unity.Entities.DynamicBuffer`1<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement>& sequences)
		ulong local3 = 0

		System.Int32 length = sequences.Length

		if (length > 0)

		    ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement item = sequences.Item

		    ProjectM.Shared.DestroyUtility.Destroy()
		    local3 += 1

		    System.Int32 length2 = sequences.Length
		endif
        
		Unity.Entities.EntityManager entityManager = this.entityManager

		ProjectM.UI.BuildMenuWallpaperOperationSystem.ResetOperationPreview(entityManager, operation) //(EntityManager entityManager, BuildMenuWallpaperOperation& operation)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		this.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    ProjectM.UI.BuildMenuWallpaperOperation buildMenuWallpaperOperation = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy componentSystem, ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuildMenuWallpaperOperationSystem_Destroy componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_000005F1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.BuildMenuWallpaperOperationSystem_Destroy/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


