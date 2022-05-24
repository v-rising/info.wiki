Type: ProjectM.Tiles.TileCollisionHelper:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: OurEpsilon
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.0005

	Method: CreateLinePolygon:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		File Offset 0x01C80A00
		Ram Offset 0x181c81600
		Virtual Method Slot: 65535

	Method: CreateMapData:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileMapCollisionMath/MapData
		File Offset 0x01C80F50
		Ram Offset 0x181c81b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePolygons
			Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
			Default Value: 
		Parameter 1:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 2:
			Name: getTileCollision
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision>
			Default Value: 
		Parameter 3:
			Name: getGameplayHeights
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights>
			Default Value: 
	Method: CreateSnapshotMapData:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
		File Offset 0x01C81060
		Ram Offset 0x181c81c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collision
			Type: Unity.Collections.NativeSlice`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: gameplayHeights
			Type: Unity.Collections.NativeSlice`1<ProjectM.Terrain.ChunkGameplayHeights>
			Default Value: 
		Parameter 2:
			Name: tilePolygons
			Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
			Default Value: 
		Parameter 3:
			Name: snapshotMapTileOffset
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: SolveSlideCollision:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x01C81250
		Ram Offset 0x181c81e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/MapData
			Default Value: 
		Parameter 1:
			Name: startPosiion
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: endPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: collisionData
			Type: ProjectM.Tiles.TileMapCollisionMath/CollisionData
			Default Value: 
		Parameter 5:
			Name: useTriangles
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: insideBounds
			Type: System.Boolean
			Default Value: 
	Method: SolveSlideCollision:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x01C81120
		Ram Offset 0x181c81d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
			Default Value: 
		Parameter 1:
			Name: startPosiion
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: endPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: collisionData
			Type: ProjectM.Tiles.TileMapCollisionMath/CollisionData
			Default Value: 
		Parameter 5:
			Name: useTriangles
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: insideBounds
			Type: System.Boolean
			Default Value: 
	Method: SolveSlideCollision:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x01D7EB30
		Ram Offset 0x181d7f730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapData
			Type: TMapData
			Default Value: 
		Parameter 1:
			Name: startPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: endPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: collisionData
			Type: ProjectM.Tiles.TileMapCollisionMath/CollisionData
			Default Value: 
		Parameter 5:
			Name: useTriangles
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: insideBounds
			Type: System.Boolean
			Default Value: 