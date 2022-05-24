Type: <>c__DisplayClass_StartBuildWallpaper_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.WallpaperStyles& styles)
		Unity.Entities.BlobAssetReference`1<ProjectM.WallpaperStyleBlob> blob = styles.Blob

		ProjectM.WallpaperStyleBlob value = .Value
		Unity.Entities.BlobAssetReference`1<ProjectM.WallpaperStyleBlob> blob2 = styles.Blob

		ProjectM.WallpaperStyleBlob value2 = .Value

		ProjectM.WallpaperStyleData item = value2.Item
		this.targetStyle = constant14
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass23_0& displayClass)
		this.styleIndex = constant1
		ProjectM.PrefabGUID targetStyle = displayClass.targetStyle
		this.targetStyle = targetStyle
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass23_0& displayClass)
		displayClass.styleIndex = constant1
		ProjectM.PrefabGUID targetStyle = this.targetStyle
		displayClass.targetStyle = targetStyle
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.WallpaperStyles wallpaperStyles = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientConsoleCommandSystem componentSystem, ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass23_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientConsoleCommandSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass23_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0/ProjectM.RunWithoutJobSystem_000000CE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0 <>c__DisplayClass_StartBuildWallpaper_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_StartBuildWallpaper_LambdaJob0>()
		return


