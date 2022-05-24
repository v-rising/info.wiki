Type: <>c__DisplayClass_IdentifyLoadedChunks


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks
	System.Void OriginalLambdaBody(Unity.Entities.Entity requestEntity, ProjectM.Terrain.LoadTerrainChunkRequest& loadChunkRequest)

		if ( == 1)

		    this.set_Item()

		    System.Boolean boolean = .Remove()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks
	System.Void ReadFromDisplayClass(ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass19_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> loadedChunks = displayClass.loadedChunks
		this.loadedChunks = loadedChunks
		this.nonLoadedChunks = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks
	System.Void WriteToDisplayClass(ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass19_0& displayClass)
		displayClass.loadedChunks = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoadingData> nonLoadedChunks = this.nonLoadedChunks
		displayClass.nonLoadedChunks = nonLoadedChunks
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Terrain.LoadTerrainChunkRequest loadTerrainChunkRequest = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.WorldLoadingManagerSystem componentSystem, ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass19_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass19_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks/ProjectM.Terrain.RunWithoutJobSystem_00000404$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks <>c__DisplayClass_IdentifyLoadedChunks = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks>()
		return


