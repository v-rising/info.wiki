Type: TerrainChunkLookup


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkLookup
	static ProjectM.Terrain.TerrainChunkLookup Create(Unity.Collections.NativeHashMap`2<ProjectM.Terrain.ChunkSceneId,Unity.Entities.Entity> terrainChunks)
		terrainChunks.m_HashMapData = constant1
		return terrainChunks



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkLookup
	System.Boolean TryGetCoreChunk(ProjectM.Terrain.TerrainChunk coordinate, Unity.Entities.Entity& terrainChunkEntity)

		ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		System.Boolean boolean = .TryGetValue()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkLookup
	System.Boolean IsCoreChunkLoaded(ProjectM.Terrain.TerrainChunk coordinate)

		if (constant1 == 0)
		endif
        

		ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		System.Boolean boolean = this.ContainsKey()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkLookup
	System.Boolean TryGetChunk(ProjectM.Terrain.ChunkSceneId chunkSceneId, Unity.Entities.Entity& terrainChunkEntity)
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		System.Boolean boolean = this.TryGetValue()
		return boolean


