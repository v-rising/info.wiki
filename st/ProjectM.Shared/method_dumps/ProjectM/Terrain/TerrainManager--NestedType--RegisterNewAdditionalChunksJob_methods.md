Type: RegisterNewAdditionalChunksJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager/RegisterNewAdditionalChunksJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.AdditionalChunkScene> additionalChunkSceneType = this.AdditionalChunkSceneType

		Unity.Collections.NativeArray`1<ProjectM.Terrain.AdditionalChunkScene> nativeArray2 = .GetNativeArray<ProjectM.Terrain.AdditionalChunkScene>()
		ulong local11 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .

		    ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()
		    ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType
		    ProjectM.Terrain.ChunkSceneType sceneType2 = chunkSceneId.SceneType

		    System.Boolean boolean = .ContainsKey()

		    if (boolean == False)

		        .set_Item()

		        .AddComponent<ProjectM.Terrain.TerrainManager/RegisteredAdditionalScene>()

		        .Add(local4) //(T& value)
		    endif
            
		    local11 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return


