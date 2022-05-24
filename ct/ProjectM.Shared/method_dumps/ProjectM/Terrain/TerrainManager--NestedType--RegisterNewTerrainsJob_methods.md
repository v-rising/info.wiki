Type: RegisterNewTerrainsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager/RegisterNewTerrainsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkSceneId> nativeArray2 = .GetNativeArray<ProjectM.Terrain.ChunkSceneId>()
		ulong local9 = 0
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    .AddComponent<ProjectM.Terrain.TerrainManager/RegisteredLoadedTerrainChunk>()

		    .set_Item()

		    System.Boolean boolean = .Remove(local9) //(T item)
		    Unity.Entities.Entity loadedEventPrefab = this.LoadedEventPrefab
		    ulong local14 = 0

		    Unity.Entities.Entity entity = .Instantiate(loadedEventPrefab) //(Entity e)

		    .SetComponent<ProjectM.Terrain.TerrainChunkLoadedEvent>(entity, local14) //(Entity e, T component)
		    ulong local16 = 0

		    if (this.IsServer == local16)

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		    else

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		    endif
            

		    System.String string = System.String.Format("[Server] Loaded Chunk {0},{1}, SceneType {2}", local21, local23, local24) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.Log(string) //(Object message)
		    local10 += 1
		     += 8
		     += 12

		    System.Int32 count2 = chunk.Count
		endif
        
		return


