Type: UnregisterDeletedTerrainsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager/UnregisterDeletedTerrainsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainManager/RegisteredLoadedTerrainChunk> nativeArray2 = .GetNativeArray<ProjectM.Terrain.TerrainManager/RegisteredLoadedTerrainChunk>()
		ulong local8 = 0
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)

		        [instruction error - managed method being called is null]

		        if (boolean != False)

		            System.Boolean boolean2 = .Remove(local8) //(TKey key)
		        endif
                

		        .RemoveComponent<ProjectM.Terrain.TerrainManager/RegisteredLoadedTerrainChunk>()

		        if (this.IsServer != False)
                    goto INSN_181F4AC04
                endif

		        INSN_181F4AC04:

		        System.String string = System.String.Format("[Server] Unloaded Chunk {0},{1}. SceneType {2}", boolean, boolean, boolean) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.Log(string) //(Object message)
		        local9 += 1
		         += 8
		         += 12

		        System.Int32 count2 = string.Count
		    endif
            
		    return


