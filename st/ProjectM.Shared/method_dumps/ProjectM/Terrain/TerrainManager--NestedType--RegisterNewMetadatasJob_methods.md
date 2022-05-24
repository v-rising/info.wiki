Type: RegisterNewMetadatasJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager/RegisterNewMetadatasJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.TerrainChunkMetadata> chunkMetadataType = this.ChunkMetadataType

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkMetadata> nativeArray2 = .GetNativeArray<ProjectM.Terrain.TerrainChunkMetadata>()

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .
		      = .
		    chunk.m_Chunk = constant17
		      = .
		    chunk.m_BatchStartEntityIndex = 
		      = .
		    chunk. = constant17
		      = .
		    chunk. = 
		      = .
		    chunk. = constant17
		      = .
		    chunk. = 
		      = .
		    chunk. = constant17
		      = .
		    chunk. = 
		      = .
		    chunk. = constant17
		    chunk. = 
		    chunk. = count
		      = .
		    chunk.m_Chunk = constant21
		      = .
		    chunk.m_BatchStartEntityIndex = 
		      = .
		    chunk. = constant21
		      = .
		    chunk. = 
		      = .
		    chunk. = constant21
		      = .
		    chunk. = 
		      = .
		    chunk. = constant21
		      = .
		    chunk. = 
		      = .
		    chunk. = constant21
		    chunk. = 
		    chunk. = count

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)
		          = this.
		        Unity.Entities.LookupCache m_Cache = this.GetSceneReference.m_Cache
		        Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.SceneReference> getSceneReference = this.GetSceneReference

		        System.Boolean isSceneMetadataLoaded = ProjectM.SceneSystemExtensions.IsSceneMetadataLoaded()

		        if (isSceneMetadataLoaded != False)

		            .AddComponent<ProjectM.Terrain.TerrainManager/LoadedMetadataTag>()
		            Unity.Entities.Entity loadedEventPrefab = this.LoadedEventPrefab

		            Unity.Entities.Entity entity = .Instantiate(loadedEventPrefab) //(Entity e)

		            .SetComponent<ProjectM.Terrain.TerrainChunkMetadataLoadedEvent>()
		        endif
                
		        local5 += 1

		        System.Int32 count2 = chunk.Count
		    endif
            
		    return


