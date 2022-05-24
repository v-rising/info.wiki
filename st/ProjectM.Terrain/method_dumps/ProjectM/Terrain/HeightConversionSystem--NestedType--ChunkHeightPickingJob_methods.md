Type: ChunkHeightPickingJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightConversionSystem/ChunkHeightPickingJob
	System.Void Execute(System.Int32 index)

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.ChunkIndexToTile(index) //(Int32 index)
		System.Int32 local5 = int2.x

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToLocal()

		System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		System.Single height2 = ProjectM.Physics.Raycasting.GetHeight()
		height2 = height

		System.UInt16 uInt16 = ProjectM.Terrain.HeightOptimization.Compress(height2) //(Single height)
		Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkBaseTerrainHeights> terrainHeights = this.TerrainHeights
		terrainHeights.m_Buffer = uInt16

		System.UInt16 uInt162 = ProjectM.Terrain.HeightOptimization.Compress(height2) //(Single height)
		Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkBaseGameplayHeights> gameplayHeights = this.GameplayHeights
		gameplayHeights.m_Buffer = uInt162
		return


