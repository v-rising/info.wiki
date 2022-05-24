Type: TileMapCollisionMath


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static ProjectM.Tiles.TileMapCollisionMath/CollisionData CheckMovingCircle(ProjectM.Tiles.TileMapCollisionMath/MapData mapData, Unity.Mathematics.float2 startPosition, Unity.Mathematics.float2 endPosition, System.Single radius, System.Byte collidesAgainstFlags, System.Boolean useTriangles)
		  = startPosition.
		  = startPosition.
		  = startPosition.
		  = startPosition.
		  = startPosition.
		  = startPosition.
		  = startPosition.
		  = startPosition.
		  = startPosition.
		  = startPosition.

		ProjectM.Tiles.TileMapCollisionMath/CollisionData collisionData = ProjectM.Tiles.TileMapCollisionMath.CheckMovingCircle<ProjectM.Tiles.TileMapCollisionMath/MapData, ProjectM.Tiles.TileMapCollisionMath/MapData/CollisionCheck>()
		System.Byte collidesAgainstFlags = collisionData.CollidesAgainstFlags
		mapData._TerrainChunks = constant13
		mapData._GetTileCollision.m_TypeIndex = collidesAgainstFlags
		return mapData



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static ProjectM.Tiles.TileMapCollisionMath/CollisionData CheckMovingCircle(ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData mapData, Unity.Mathematics.float2 startPosition, Unity.Mathematics.float2 endPosition, System.Single radius, System.Byte collidesAgainstFlags, System.Boolean useTriangles)
		  = startPosition.
		  = startPosition.
		  = startPosition.
		  = startPosition.
		  = startPosition.
		  = startPosition.

		ProjectM.Tiles.TileMapCollisionMath/CollisionData collisionData = ProjectM.Tiles.TileMapCollisionMath.CheckMovingCircle<ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData, ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData/CollisionCheck>()
		System.Byte collidesAgainstFlags = collisionData.CollidesAgainstFlags
		mapData.Collision = constant12
		mapData.GameplayHeights.m_Stride = collidesAgainstFlags
		return mapData



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static ProjectM.Tiles.TileMapCollisionMath/TileType GetTileType(Unity.Collections.NativeSlice`1<System.Byte> collision, System.Byte collidesAgainstFlags, Unity.Mathematics.int2 tileXY, Unity.Mathematics.int2 tileOffset, System.Int32 tileIndexWidthMultiplier, System.Boolean useTriangles, System.Int32& tileIndex, System.Byte& tileCollisionFlags, System.Byte& overlappingCollisionFlags)
		System.Int32 local9 = tileXY.x
		local9 -= tileOffset
		tileXY -= tileOffset
		local9 += local9

		System.Byte item = collision.Item

		if ( != 0)

		    if (local9 > 0)

		        if (local9 < item)

		            if (local9 > 0)

		                if (local9 < item)
		                    System.Int32 local12 = local9 + 1
		                    local12 += local9

		                    System.Byte item2 = collision.Item
		                    local9 += local9
		                    System.Int32 local14 = local9 + 1

		                    System.Byte item3 = collision.Item
		                    System.Int32 local16 = local9 - 1
		                    local16 += local9

		                    System.Byte item4 = .Item
		                    System.Int32 local18 = local9 - 1

		                    System.Byte item5 = .Item

		                    if (constant18 != constant19)

		                        if (item4 == constant20)

		                            if (item5 == constant21)
		                            else

		                                if (constant18 != )

		                                    if (item4 == constant22)

		                                        if (item3 == constant23)
		                                        else

		                                            if (constant19 != local9)

		                                                if (item2 == constant24)

		                                                    if (item5 == constant25)
		                                                    else

		                                                        if (local9 != )

		                                                            if (item2 == constant26)

		                                                                if (item3 == constant27)
		                                                                else
		                                                                    System.Int64 local25 = 1
		                                                                endif
                                                                        
		                                                                return local25



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static ProjectM.Tiles.TileMapCollisionMath/CollisionData CheckMovingCircle(TMapData mapData, Unity.Mathematics.float2 startPosition, Unity.Mathematics.float2 endPosition, System.Single radius, System.Byte collidesAgainstFlags, System.Boolean useTriangles)
		ulong local6 = 0
		ulong local10 = 0
		ulong local11 = 0

		Unity.Mathematics.int2 mapTileOffset = startPosition.MapTileOffset
		System.Single local15 =  * 0.5
		System.Single local16 =  * 0.5

		Unity.Mathematics.int2 mapSizeInTiles = startPosition.MapSizeInTiles

		ProjectM.Tiles.TileMapCollisionMath.GetTileBoundsExclusive()

		..ctor(local6, local6, local6, local6) //(Int32 minX, Int32 minY, Int32 maxX, Int32 maxY)
		System.Int32 2 = 2

		ProjectM.Tiles.TileMapCollisionMath/MapData/CollisionCheck collisionCheck = .StartCollisionCheck()
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (local11 < boolean)

		        while (local11 < boolean)
		            ulong local27 = 0

		            System.Int32 tileIndexWidthMultiplier = startPosition.TileIndexWidthMultiplier

		            ProjectM.Tiles.TileMapCollisionMath/TileType tileType = ProjectM.Tiles.TileMapCollisionMath.GetTileType()

		            if (tileType <= 5)
		                 += constant13
		                  = startPosition.
		                  = startPosition.
		                  = startPosition.
		                  = startPosition.
		                  = startPosition.

		                Unity.Mathematics.float2 float2 = startPosition.TileToWorld(local11, local11) //(Int32 x, Int32 y)

		                System.Boolean boolean2 = ProjectM.Tiles.TileMapCollisionMath.CheckTilePolygonCollision()

		                if (boolean2 != False)
		                endif
                        
		                local11 += 1
		                local11 += 1
		            endwhile
                    
		            goto INSN_182311F53
                    

		            System.Boolean boolean3 = tileType.MoveNext(local27) //(CollisionIntersection& intersection)

		            if (boolean3 == False)
		            endif
                    

		            .Dispose()
		            mapData. = local11
		            mapData. = local11
		            return mapData



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static System.Boolean CheckStaticCircle(ProjectM.Tiles.TileMapCollisionMath/MapData mapData, Unity.Mathematics.float2 startPosition, System.Single radius, System.Byte collidesAgainstFlags)
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local4 = mapData._GetTileCollision
		  = mapData.



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static System.Boolean CheckStaticCircle(TMapData mapData, Unity.Mathematics.float2 circlePosition, System.Single circleRadius, System.Byte collidesAgainstFlags)
		. = 0
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		return constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static System.Boolean CheckStaticCircle(TMapData mapData, Unity.Mathematics.float2 circlePosition, System.Single circleRadius, System.Byte collidesAgainstFlags, System.Boolean& insideBounds)
		ulong local5 = 0
		ulong local9 = 0

		Unity.Mathematics.int2 mapTileOffset = mapData.MapTileOffset

		Unity.Mathematics.int2 mapSizeInTiles = mapData.MapSizeInTiles

		ProjectM.Tiles.TileMapCollisionMath.GetTileBoundsExclusive()

		..ctor()
		System.Int32 2 = 2

		ProjectM.Tiles.TileMapCollisionMath/MapData/CollisionCheck collisionCheck = .StartCollisionCheck()
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.
		  = collisionCheck.

		System.Boolean boolean = .MoveNext(local9) //(CollisionIntersection& intersection)

		if (boolean != False)

		    if ( < boolean)

		        while ( < boolean)
		             -= boolean
		            boolean -= boolean

		            System.Int32 tileIndexWidthMultiplier = mapData.TileIndexWidthMultiplier
		            System.Int32 local25 = tileIndexWidthMultiplier * local17
		            local25 += 

		            System.Byte item = .Item

		            if (collidesAgainstFlags != item)

		                Unity.Mathematics.float2 float2 = mapData.TileToWorld()

		                System.Boolean boolean2 = ProjectM.Tiles.TileMapCollisionMath.CheckCircleVsRectangleCollision()

		                if (boolean2 != False)
                            goto INSN_18231298B
                        endif
		            endif
                    
		             += 1
		             += 1
		        endwhile
                
		        goto INSN_18231291A
                

		        System.Boolean boolean3 = item.MoveNext(local9) //(CollisionIntersection& intersection)

		        if (boolean3 == False)
		        endif
                

		        .Dispose()
		        ulong local33 = 0
		        return local33

		        INSN_18231298B:

		        .Dispose()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static System.Boolean CheckCircleVsRectangleCollision(Unity.Mathematics.float2 circlePosition, System.Single circleRadius, Unity.Mathematics.float2 rectanglePosition, Unity.Mathematics.float2 rectangleSize)

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (rectangleSize > constant1)
		    endif
            
		endif
        

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_18370B7F8
        endif

		if ( <= rectangleSize)
            goto INSN_18370B7FB
        endif

		INSN_18370B7F8:

		INSN_18370B7FB:

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_18370B828
        endif

		if (constant4 <= constant6)
            goto INSN_18370B82C
        endif

		INSN_18370B828:

		INSN_18370B82C:

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_18370B840
        endif

		if (constant5 <= constant6)
            goto INSN_18370B844
        endif

		INSN_18370B840:

		INSN_18370B844:
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static System.Boolean CheckTilePolygonCollision(Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> tilePolygons, Unity.Mathematics.float2 startPosition, Unity.Mathematics.float2 endPosition, System.Single radius, Unity.Mathematics.float2 tilePosition, Unity.Mathematics.float2& collisionPoint, Unity.Mathematics.float2& collisionNormal)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 m_Length = tilePolygons.m_Length
		  = .
		Unity.Mathematics.float2 zero = Unity.Mathematics.float2.zero
		  = .
		Unity.Mathematics.float2 zero2 = Unity.Mathematics.float2.zero

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = ProjectM.Tiles.TileMapCollisionMath.CheckMovingCircleToLineCollision()

		    if (boolean != False)
		    endif
            
		     += 16
		endif
        
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static Unity.Mathematics.float2 GetClosestPointOnLine(Unity.Mathematics.float2 lineStart, Unity.Mathematics.float2 lineEnd, Unity.Mathematics.float2 position)

		Unity.Mathematics.float2 closestPointOnLine = ProjectM.Tiles.TileMapCollisionMath.GetClosestPointOnLine()
		return closestPointOnLine



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static Unity.Mathematics.float2 GetClosestPointOnLine(Unity.Mathematics.float2 lineStart, Unity.Mathematics.float2 lineEnd, Unity.Mathematics.float2 position, Unity.Mathematics.float2& limitedClosestPoint)
		ulong local4 = 0

		if (local4 <= )
		    limitedClosestPoint.x = lineEnd
		else
		endif
        
		return position



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static System.Boolean CheckLineToLineCollision(Unity.Mathematics.float2 lineStartA, Unity.Mathematics.float2 lineEndA, Unity.Mathematics.float2 lineStartB, Unity.Mathematics.float2 lineEndB, Unity.Mathematics.float2& collisionPoint)
		  = .
		Unity.Mathematics.float2 zero = Unity.Mathematics.float2.zero
		ulong local7 = 0
		return local7

		[instruction error - managed method being called is null]

		if (constant13 == 0)

		    if (lineEndA <= lineStartA)
		    else
		    endif
            

		    [instruction error - managed method being called is null]

		    if (constant13 != 0)
                goto INSN_18370BA55
            endif

		    if (lineStartA <= lineEndA)
                goto INSN_18370BA59
            endif

		    INSN_18370BA55:

		    INSN_18370BA59:

		    System.Single single = Unity.Mathematics.math.min()

		    System.Single single2 = Unity.Mathematics.math.max()

		    System.Single single3 = Unity.Mathematics.math.min()

		    System.Single single4 = Unity.Mathematics.math.max()

		    System.Single single5 = Unity.Mathematics.math.min()

		    System.Single single6 = Unity.Mathematics.math.max()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static System.Boolean CheckMovingCircleToLineCollision(Unity.Mathematics.float2 circleStartPosition, Unity.Mathematics.float2 circleEndPosition, System.Single circleRadius, Unity.Mathematics.float2 lineStart, Unity.Mathematics.float2 lineEnd, Unity.Mathematics.float2& collisionPoint, Unity.Mathematics.float2& collisionNormal)
		ulong local7 = 0
		  = .
		Unity.Mathematics.float2 zero = Unity.Mathematics.float2.zero
		  = .
		Unity.Mathematics.float2 zero2 = Unity.Mathematics.float2.zero
		Unity.Mathematics.float2 zero3 = Unity.Mathematics.float2.zero
		  = .
		  = .
		Unity.Mathematics.float2 zero4 = Unity.Mathematics.float2.zero
		ulong local15 = 0

		if (zero3 <= local15)
		      = circleRadius * .

		    Unity.Mathematics.float2 closestPointOnLine = ProjectM.Tiles.TileMapCollisionMath.GetClosestPointOnLine()

		    Unity.Mathematics.float2 closestPointOnLine2 = ProjectM.Tiles.TileMapCollisionMath.GetClosestPointOnLine()

		    Unity.Mathematics.float2 closestPointOnLine3 = ProjectM.Tiles.TileMapCollisionMath.GetClosestPointOnLine()

		    Unity.Mathematics.float2 closestPointOnLine4 = ProjectM.Tiles.TileMapCollisionMath.GetClosestPointOnLine()

		    System.Boolean boolean = ProjectM.Tiles.TileMapCollisionMath.CheckLineToLineCollision()

		    if (boolean == False)

		        if (circleRadius <= circleEndPosition)

		            if (circleRadius <= lineStart)
		            else
		            endif
                    

		            if (circleRadius == )
                        goto INSN_18370C1EE
                    endif

		            System.Single single = Unity.Mathematics.math.length()

		            if (circleRadius != )
                        goto INSN_18370BEA5
                    endif

		            INSN_18370BEA5:

		            Unity.Mathematics.float2 closestPointOnLine5 = ProjectM.Tiles.TileMapCollisionMath.GetClosestPointOnLine()

		            System.Single single2 = Unity.Mathematics.math.distance()

		            System.Single single3 = Unity.Mathematics.math.distance()

		            if (circleRadius == )
                        goto INSN_18370BF20
                    endif

		            INSN_18370BF20:
		              = single2 * .

		            Unity.Mathematics.float2 closestPointOnLine6 = ProjectM.Tiles.TileMapCollisionMath.GetClosestPointOnLine()

		            if (circleRadius != )
                        goto INSN_18370C0BD
                    endif

		            if (circleRadius != )
                        goto INSN_18370C0BD
                    endif
		            ulong local32 = 0

		            if (local32 > circleEndPosition)
                        goto INSN_18370BFED
                    endif

		            if (circleEndPosition <= single)
                        goto INSN_18370BFF5
                    endif

		            INSN_18370BFED:

		            if ( == 0)
                        goto INSN_18370C1EE
                    endif

		            INSN_18370BFF5:

		            if ( != 0)
                        goto INSN_18370C047
                    endif

		            if ( == 0)
                        goto INSN_18370C056
                    endif

		            INSN_18370C047:

		            Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalize()

		            INSN_18370C056:
		            return True

		            INSN_18370C0BD:

		            Unity.Mathematics.float2 closestPointOnLine7 = ProjectM.Tiles.TileMapCollisionMath.GetClosestPointOnLine()

		            if (constant38 == 0)
                        goto INSN_18370C0ED
                    endif

		            INSN_18370C0ED:

		            if (circleRadius <= local7)
                        goto INSN_18370C1EE
                    endif

		            if (circleRadius != local7)
                        goto INSN_18370C1B1
                    endif

		            if (circleRadius == local7)
                        goto INSN_18370C1C0
                    endif

		            INSN_18370C1B1:

		            Unity.Mathematics.float2 float22 = Unity.Mathematics.math.normalize()

		            INSN_18370C1C0:
		              = local14 * .
		              = closestPointOnLine7 * .

		            INSN_18370C1EE:
		              = .
		            Unity.Mathematics.float2 zero5 = Unity.Mathematics.float2.zero
		              = .
		            Unity.Mathematics.float2 zero6 = Unity.Mathematics.float2.zero
		        endif
                
		          = .
		        Unity.Mathematics.float2 zero7 = Unity.Mathematics.float2.zero



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static System.Void GetTileBoundsExclusive(Unity.Mathematics.float2 circleStartPosition, Unity.Mathematics.float2 circleEndPosition, System.Single circleRadius, Unity.Mathematics.int2 mapSizeInTiles, System.Int32& startTileX, System.Int32& startTileY, System.Int32& endTileX, System.Int32& endTileY, System.Boolean& isInsideBounds)

		if ( > )
		else
		endif
        

		if (constant1 <= constant2)
            goto INSN_18370CA08
        endif

		INSN_18370CA08:

		if ( > )
            goto INSN_18370CA13
        endif

		INSN_18370CA13:

		if (constant2 > constant1)
            goto INSN_18370CA1B
        endif

		INSN_18370CA1B:
		ulong local9 = 0

		ProjectM.Tiles.TileMapCollisionMath.GetTileFromPosition()

		ProjectM.Tiles.TileMapCollisionMath.GetTileFromPosition()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileMapCollisionMath
	static System.Void GetTileFromPosition(Unity.Mathematics.float2 position, System.Int32& tileX, System.Int32& tileY, System.Boolean useCeiling)
		System.Single local4 = position * 2

		if (useCeiling == False)
		    System.Single local6 =  * 2
		    tileX.m_value = Math
		else
		    System.Single local8 =  * 2
		    tileX.m_value = Math
		endif
        
		tileY.m_value = Math
		return


