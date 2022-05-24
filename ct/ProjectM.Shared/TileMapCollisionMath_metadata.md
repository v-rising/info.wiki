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
		File Offset 0x0370B1A0
		Ram Offset 0x18370c3a0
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
		File Offset 0x0370B080
		Ram Offset 0x18370c280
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
		File Offset 0x0370BAC0
		Ram Offset 0x18370ccc0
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
		File Offset 0x02310850
		Ram Offset 0x182311a50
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
		File Offset 0x0370B2D0
		Ram Offset 0x18370c4d0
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
		File Offset 0x023117A0
		Ram Offset 0x1823129a0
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
		File Offset 0x023113D0
		Ram Offset 0x1823125d0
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
		File Offset 0x0370A580
		Ram Offset 0x18370b780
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
		File Offset 0x0370B3C0
		Ram Offset 0x18370c5c0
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
		File Offset 0x0370B680
		Ram Offset 0x18370c880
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
		File Offset 0x0370B6A0
		Ram Offset 0x18370c8a0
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
		File Offset 0x0370A6A0
		Ram Offset 0x18370b8a0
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
		File Offset 0x0370A910
		Ram Offset 0x18370bb10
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
		File Offset 0x0370B7B0
		Ram Offset 0x18370c9b0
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
		File Offset 0x0370B920
		Ram Offset 0x18370cb20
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