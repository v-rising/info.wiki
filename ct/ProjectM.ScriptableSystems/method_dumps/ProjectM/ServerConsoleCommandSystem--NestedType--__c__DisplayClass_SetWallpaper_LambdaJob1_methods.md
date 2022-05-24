Type: <>c__DisplayClass_SetWallpaper_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.Wallpaper_TwoSplits& wallpaper, ProjectM.WallpaperStyles& styles)
		Unity.Entities.BlobAssetReference`1<ProjectM.WallpaperStyleBlob> blob = styles.Blob

		ProjectM.WallpaperStyleBlob value = .Value
		wallpaper.ActiveIndex_0 = constant7
		wallpaper.ActiveIndex_180 = constant7
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass18_0& displayClass)
		this.styleIndex = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass18_0& displayClass)
		displayClass.styleIndex = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Wallpaper_TwoSplits wallpaper_TwoSplits = runtimes.For(local5) //(Int32 i)

		    ProjectM.WallpaperStyles wallpaperStyles = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.ServerConsoleCommandSystem componentSystem, ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass18_0& displayClass)
		ulong local3 = 0

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1/ProjectM.RunWithoutJobSystem_00000256$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1 <>c__DisplayClass_SetWallpaper_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_SetWallpaper_LambdaJob1>()
		return


