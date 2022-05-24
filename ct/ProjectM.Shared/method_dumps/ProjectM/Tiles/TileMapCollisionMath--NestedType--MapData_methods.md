Type: MapData


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/MapData
	System.Void .ctor(ProjectM.Terrain.TerrainChunkLookup terrainChunks, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> getTileCollision, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> getGameplayHeights, ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons)
		  = getTileCollision.
		this._TerrainChunks = constant2
		this._GetTileCollision = constant3
		this. = 
		  = getGameplayHeights.
		this._GetGameplayHeights = constant4
		this. = 
		this._TilePolygonData = constant4
		this._TilePolygonData.TriangleTopLeft = 
		this._TilePolygonData.TriangleTopRight = constant4
		this._TilePolygonData.TriangleBottomLeft = 
		this._TilePolygonData.TriangleBottomRight = constant4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/MapData
	Unity.Mathematics.int2 get_MapSizeInTiles()
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/MapData
	Unity.Mathematics.int2 get_MapTileOffset()
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/MapData
	System.Int32 get_TileIndexWidthMultiplier()
		return 320



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/MapData
	ProjectM.Tiles.TileMapCollisionMath/TilePolygons get_TilePolygons()
		this._TerrainChunks = 
		this._GetTileCollision = 
		this. = 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/MapData
	ProjectM.Terrain.TerrainChunkLookup get_TerrainChunks()
		this._TerrainChunks = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/MapData
	Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> get_GetTileCollision()
		this._TerrainChunks = 
		this._GetTileCollision = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/MapData
	ProjectM.Tiles.TileMapCollisionMath/MapData/CollisionCheck StartCollisionCheck(ProjectM.BoundsMinMax worldBounds, Unity.Collections.Allocator allocator)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 10 = 10

		allocator.LogIfUnreasonable(10, local5) //(BoundsCheckSource source, Int32 guidHash)
		ulong local6 = 0
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> local8 = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()
		this._TerrainChunks = constant9
		this._GetTileCollision = 
		this. = constant9



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/MapData
	Unity.Mathematics.float2 TileToWorld(System.Int32 x, System.Int32 y)
		x = y

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld(x, x) //(Int32 x, Int32 y)
		return float2


