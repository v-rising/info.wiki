Type: <>c__DisplayClass_ReplaceDropTablesByChunk


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>& dropTableBuffer, Unity.Transforms.Translation& translation)
		  = translation.
		ulong local4 = 0

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		System.Int32 length = dropTableBuffer.Length

		if (length > 0)

		    T item = .Item
		      = .

		    System.Boolean boolean = this.TryFind()

		    if (boolean != False)

		        dropTableBuffer.set_Item()
		    endif
            
		    local4 += 1

		    System.Int32 length2 = dropTableBuffer.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk
	System.Void ReadFromDisplayClass(ProjectM.ReplaceDropTablesByChunkSystem/<>c__DisplayClass2_0& displayClass)
		this.dropTableByChunkLookup = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk
	System.Void WriteToDisplayClass(ProjectM.ReplaceDropTablesByChunkSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.dropTableByChunkLookup = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Transforms.Translation translation = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk
	System.Void ScheduleTimeInitialize(ProjectM.ReplaceDropTablesByChunkSystem componentSystem, ProjectM.ReplaceDropTablesByChunkSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ReplaceDropTablesByChunkSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk/ProjectM.RunWithoutJobSystem_00000D9F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk <>c__DisplayClass_ReplaceDropTablesByChunk = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ReplaceDropTablesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceDropTablesByChunk>()
		return


