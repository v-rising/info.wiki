Type: <>c__DisplayClass_FindNewChunkObjectOwnersJob_Build


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build
	System.Void OriginalLambdaBody(ProjectM.Terrain.TerrainChunkLoadedEvent& loadedEvent)
		Unity.Entities.Entity chunkEntity = loadedEvent.ChunkEntity

		this.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build
	System.Void ReadFromDisplayClass(ProjectM.Terrain.ChunkObjectManager/<>c__DisplayClass16_0& displayClass)
		this.newChunkObjectOwners = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build
	System.Void WriteToDisplayClass(ProjectM.Terrain.ChunkObjectManager/<>c__DisplayClass16_0& displayClass)
		displayClass.newChunkObjectOwners = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Terrain.TerrainChunkLoadedEvent terrainChunkLoadedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.ChunkObjectManager componentSystem, ProjectM.Terrain.ChunkObjectManager/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ChunkObjectManager componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build/ProjectM.Terrain.RunWithoutJobSystem_00000F44$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build <>c__DisplayClass_FindNewChunkObjectOwnersJob_Build = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build>()
		return


