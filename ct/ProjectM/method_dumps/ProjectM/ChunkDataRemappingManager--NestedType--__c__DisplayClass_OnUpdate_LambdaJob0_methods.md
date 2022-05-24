Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Terrain.TerrainChunkLoadedEvent& loadedEvent)
		Unity.Entities.Entity chunkEntity = loadedEvent.ChunkEntity

		System.Boolean boolean = this.HasComponent(chunkEntity) //(Entity entity)
		ulong local5 = 0

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = this.Item

		    System.Int32 length = this.Length

		    if (length > 0)

		        if ( == 1)

		            System.Int32 length2 = this.Length

		            if (length2 <= 0)
                        goto INSN_181B24427
                    endif

		            ProjectM.ReplaceDropTableElement item2 = this.Item
		            ProjectM.PrefabGUID local11 = item2.OriginalDropTable

		            .set_Item(local5, local11) //(TKey key, TValue value)
		            local5 += 1

		            System.Int32 length3 = .Length
		        else
		              = loadedEvent.

		            System.String string = System.String.Format()

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        Unity.Entities.Entity chunkEntity2 = loadedEvent.ChunkEntity

		        System.Boolean boolean2 = .HasComponent(chunkEntity2) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_181B24578
                endif

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        System.Int32 length4 = .Length

		        if (length4 <= 0)
                    goto INSN_181B24578
                endif

		        if ( != 1)
                    goto INSN_181B24508
                endif

		        System.Int32 length5 = .Length

		        if (length5 <= 0)
                    goto INSN_181B24578
                endif

		        ProjectM.ReplaceRandomizedSpawnChainElement item4 = .Item
		        ProjectM.PrefabGUID local23 = item4.RandomizedSpawnChain

		        .set_Item(local5, local23) //(TKey key, TValue value)
		        local5 += 1

		        System.Int32 length6 = .Length
		        return

		        INSN_181B24508:
		          = loadedEvent.

		        System.String string2 = System.String.Format()

		        UnityEngine.Debug.LogError(string2) //(Object message)

		        INSN_181B24578:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ChunkDataRemappingManager/<>c__DisplayClass10_0& displayClass)
		  = displayClass.
		this.getReplaceDropTable = constant1
		this. = 
		  = displayClass.
		Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<ProjectM.PrefabGUID>,ProjectM.PrefabGUID> dropTableHashMap = displayClass.dropTableHashMap
		this.dropTableHashMap = dropTableHashMap
		Unity.Entities.BufferFromEntity`1<ProjectM.ReplaceRandomizedSpawnChainElement> getReplaceRandomizedSpawnChain = displayClass.getReplaceRandomizedSpawnChain
		this.getReplaceRandomizedSpawnChain = getReplaceRandomizedSpawnChain
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<ProjectM.PrefabGUID>,ProjectM.PrefabGUID> randomizedSpawnTableHashMap = displayClass.randomizedSpawnTableHashMap
		this.randomizedSpawnTableHashMap = randomizedSpawnTableHashMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ChunkDataRemappingManager/<>c__DisplayClass10_0& displayClass)
		  = this.
		displayClass.getReplaceDropTable = constant1
		displayClass. = 
		  = this.
		Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<ProjectM.PrefabGUID>,ProjectM.PrefabGUID> dropTableHashMap = this.dropTableHashMap
		displayClass.dropTableHashMap = dropTableHashMap
		Unity.Entities.BufferFromEntity`1<ProjectM.ReplaceRandomizedSpawnChainElement> getReplaceRandomizedSpawnChain = this.getReplaceRandomizedSpawnChain
		displayClass.getReplaceRandomizedSpawnChain = getReplaceRandomizedSpawnChain
		displayClass. = 
		Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<ProjectM.PrefabGUID>,ProjectM.PrefabGUID> randomizedSpawnTableHashMap = this.randomizedSpawnTableHashMap
		displayClass.randomizedSpawnTableHashMap = randomizedSpawnTableHashMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Terrain.TerrainChunkLoadedEvent terrainChunkLoadedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ChunkDataRemappingManager componentSystem, ProjectM.ChunkDataRemappingManager/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ChunkDataRemappingManager componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000B3F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


