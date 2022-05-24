Type: ProjectM.Tiles.TileMapCollisionMath:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Tiles.TileMapCollisionMath/Line
		ProjectM.Tiles.TileMapCollisionMath/CollisionData
		ProjectM.Tiles.TileMapCollisionMath/CollisionIntersection
		ProjectM.Tiles.TileMapCollisionMath/ICollisionCheck
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		ProjectM.Tiles.TileMapCollisionMath/IMapData`1
		ProjectM.Tiles.TileMapCollisionMath/IMapDataAccess
		ProjectM.Tiles.TileMapCollisionMath/MapData
		ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
		ProjectM.Tiles.TileMapCollisionMath/TileType

	Method: CheckMovingCircle:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileMapCollisionMath/CollisionData
		File Offset 0x01C81FB0
		Ram Offset 0x181c82bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/MapData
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
			Name: collidesAgainstFlags
			Type: System.Byte
			Default Value: 
		Parameter 5:
			Name: useTriangles
			Type: System.Boolean
			Default Value: 
	Method: CheckMovingCircle:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileMapCollisionMath/CollisionData
		File Offset 0x01C81E90
		Ram Offset 0x181c82a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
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
			Name: collidesAgainstFlags
			Type: System.Byte
			Default Value: 
		Parameter 5:
			Name: useTriangles
			Type: System.Boolean
			Default Value: 
	Method: GetTileType:
		Accessibility: Private
		Return Type: ProjectM.Tiles.TileMapCollisionMath/TileType
		File Offset 0x01C828D0
		Ram Offset 0x181c834d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collision
			Type: Unity.Collections.NativeSlice`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: collidesAgainstFlags
			Type: System.Byte
			Default Value: 
		Parameter 2:
			Name: tileXY
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 3:
			Name: tileOffset
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 4:
			Name: tileIndexWidthMultiplier
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: useTriangles
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: tileIndex
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: tileCollisionFlags
			Type: System.Byte
			Default Value: 
		Parameter 8:
			Name: overlappingCollisionFlags
			Type: System.Byte
			Default Value: 
	Method: CheckMovingCircle:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileMapCollisionMath/CollisionData
		File Offset 0x01D80010
		Ram Offset 0x181d80c10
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
			Name: collidesAgainstFlags
			Type: System.Byte
			Default Value: 
		Parameter 5:
			Name: useTriangles
			Type: System.Boolean
			Default Value: 
	Method: CheckStaticCircle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C820E0
		Ram Offset 0x181c82ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/MapData
			Default Value: 
		Parameter 1:
			Name: startPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: collidesAgainstFlags
			Type: System.Byte
			Default Value: 
	Method: CheckStaticCircle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D80F60
		Ram Offset 0x181d81b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapData
			Type: TMapData
			Default Value: 
		Parameter 1:
			Name: circlePosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: circleRadius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: collidesAgainstFlags
			Type: System.Byte
			Default Value: 
	Method: CheckStaticCircle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D80B90
		Ram Offset 0x181d81790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapData
			Type: TMapData
			Default Value: 
		Parameter 1:
			Name: circlePosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: circleRadius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: collidesAgainstFlags
			Type: System.Byte
			Default Value: 
		Parameter 4:
			Name: insideBounds
			Type: System.Boolean
			Default Value: 
	Method: CheckCircleVsRectangleCollision:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01C81390
		Ram Offset 0x181c81f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: circlePosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: circleRadius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: rectanglePosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: rectangleSize
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: CheckTilePolygonCollision:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01C821D0
		Ram Offset 0x181c82dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePolygons
			Type: Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line>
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
			Name: tilePosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 5:
			Name: collisionPoint
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 6:
			Name: collisionNormal
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: GetClosestPointOnLine:
		Accessibility: Private
		Return Type: Unity.Mathematics.float2
		File Offset 0x01C82490
		Ram Offset 0x181c83090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lineStart
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: lineEnd
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: GetClosestPointOnLine:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x01C824B0
		Ram Offset 0x181c830b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lineStart
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: lineEnd
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: limitedClosestPoint
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: CheckLineToLineCollision:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01C814B0
		Ram Offset 0x181c820b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lineStartA
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: lineEndA
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: lineStartB
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: lineEndB
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 4:
			Name: collisionPoint
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: CheckMovingCircleToLineCollision:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01C81720
		Ram Offset 0x181c82320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: circleStartPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: circleEndPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: circleRadius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: lineStart
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 4:
			Name: lineEnd
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 5:
			Name: collisionPoint
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 6:
			Name: collisionNormal
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: GetTileBoundsExclusive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C825C0
		Ram Offset 0x181c831c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: circleStartPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: circleEndPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: circleRadius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: mapSizeInTiles
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 4:
			Name: startTileX
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: startTileY
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: endTileX
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: endTileY
			Type: System.Int32
			Default Value: 
		Parameter 8:
			Name: isInsideBounds
			Type: System.Boolean
			Default Value: 
	Method: GetTileFromPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C82730
		Ram Offset 0x181c83330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: tileX
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: tileY
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: useCeiling
			Type: System.Boolean
			Default Value: 