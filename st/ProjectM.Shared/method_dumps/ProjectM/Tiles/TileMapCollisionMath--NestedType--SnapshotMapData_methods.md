Type: SnapshotMapData


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
	ProjectM.Tiles.TileMapCollisionMath/TilePolygons ProjectM.Tiles.TileMapCollisionMath.IMapData<ProjectM.Tiles.TileMapCollisionMath.SnapshotMapData.CollisionCheck>.get_TilePolygons()
		this.Collision = 
		this.GameplayHeights = 
		this.TilePolygons = 
		this.TilePolygons.TriangleTopLeft = 
		this.TilePolygons.TriangleTopRight = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
	System.Int32 ProjectM.Tiles.TileMapCollisionMath.IMapData<ProjectM.Tiles.TileMapCollisionMath.SnapshotMapData.CollisionCheck>.get_TileIndexWidthMultiplier()
		return 50



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
	Unity.Mathematics.int2 ProjectM.Tiles.TileMapCollisionMath.IMapData<ProjectM.Tiles.TileMapCollisionMath.SnapshotMapData.CollisionCheck>.get_MapSizeInTiles()
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
	Unity.Mathematics.int2 ProjectM.Tiles.TileMapCollisionMath.IMapData<ProjectM.Tiles.TileMapCollisionMath.SnapshotMapData.CollisionCheck>.get_MapTileOffset()
		Unity.Mathematics.int2 mapTileOffset = this.MapTileOffset
		return mapTileOffset



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
	System.Void .ctor(Unity.Collections.NativeSlice`1<System.Byte> collision, Unity.Collections.NativeSlice`1<ProjectM.Terrain.ChunkGameplayHeights> gameplayHeights, ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons, Unity.Mathematics.int2 mapTileOffset)
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this.MapTileOffset = 0
		this.Collision = constant1
		this.GameplayHeights = constant3
		this.TilePolygons = constant4
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this.TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this.TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this.TilePolygons.TriangleBottomLeft = triangleBottomLeft
		this.TilePolygons.TriangleBottomRight = triangleBottomRight
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
	ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData/CollisionCheck ProjectM.Tiles.TileMapCollisionMath.IMapData<ProjectM.Tiles.TileMapCollisionMath.SnapshotMapData.CollisionCheck>.StartCollisionCheck(ProjectM.BoundsMinMax worldBounds, Unity.Collections.Allocator allocator)
		  = worldBounds.
		ulong local3 = 0
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.
		  = worldBounds.

		ProjectM.BoundsMinMax boundsMinMax = .Offset()
		ulong local6 = 0

		..ctor()
		this.Collision = constant5
		this.GameplayHeights = 
		this.TilePolygons = 
		this.TilePolygons.TriangleTopLeft = 
		this.TilePolygons.TriangleTopRight = 
		this.TilePolygons.TriangleBottomLeft = 
		this.TilePolygons.TriangleBottomRight = 
		this.MapTileOffset = 0
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
	Unity.Mathematics.float2 TileToWorld(System.Int32 x, System.Int32 y)
		x = y

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToLocal(x, x) //(Int32 x, Int32 y)
		return float2


