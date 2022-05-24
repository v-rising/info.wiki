Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.WallpaperForceDamaged& forceDamaged)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = this.PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.WallpaperForceDamaged wallpaperForceDamaged = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(wallpaperForceDamaged) //(WallpaperForceDamaged& forceDamaged)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.WallpaperSystem componentSystem)
		ulong local2 = 0

		this.ScheduleTimeInitialize(componentSystem, local2) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Presentation.RunWithoutJobSystem_0000028B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


