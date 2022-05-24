Type: TravelBuffHelpers


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffHelpers
	static Unity.Mathematics.float2 FindTravelEndPosition(Unity.Mathematics.float3 startPosition, Unity.Mathematics.float2 endPosition, ProjectM.MapCollision& mapCollision, TMapData& mapData, System.Boolean stopAtHighCollision, System.Single maxHeightDiff, System.Boolean denyLowerHeight, System.Single extraDistanceAllowed, System.Boolean findMaxValidPos)
		System.Single single = startPosition.z

		System.Single single2 = Unity.Mathematics.math.length()
		ulong local13 = 0

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalizesafe()
		ulong local19 = 0

		if (1 > 0)
		    System.Single single3 = startPosition.z
		    single = single2
		    single2 = single3

		    if (local19 == )
		        System.Single single4 = startPosition.y
		        System.Single single5 = startPosition.z
		    endif
            
		      = single2.
		    startPosition.x = constant9
		      = single2.
		    startPosition. = local13
		      = single2.
		    startPosition. = constant9
		      = single2.
		    startPosition. = local13
		      = single2.
		    startPosition. = constant9
		      = single2.
		    startPosition. = local13
		      = single2.
		    startPosition. = constant9
		      = single2.
		    startPosition. = local13
		      = single2.
		    startPosition. = constant9
		      = single2.
		    startPosition. = local13
		    startPosition. = constant9
		      = single2.

		    if (constant8 != 0)
                goto INSN_181D855B6
            endif

		    if (single2 != 0)
                goto INSN_181D855A1
            endif

		    INSN_181D855A1:
		    local19 += 1

		    INSN_181D855B6:

		    if (1 != 0)
                goto INSN_181D85695
            endif

		    if (1 != 0)
                goto INSN_181D85695
            endif
		endif
        
		System.Single single6 = startPosition.z
		  =  * .
		  =  * .
		  = single6.
		  = single6.

		if (single6 != 0)
            goto INSN_181D8569C
        endif

		INSN_181D85695:

		INSN_181D8569C:
		return single6



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffHelpers
	static System.Boolean TryGetFirstValidPositionBetweenPoints(Unity.Mathematics.float3 startPosition, Unity.Mathematics.float2 endPosition, ProjectM.MapCollision& mapCollision, TMapData& mapData, System.Single stepSize, System.Single maxHeightDiff, System.Boolean allowLowerHeight, System.Boolean stopAtHighCollision, Unity.Mathematics.float3& result)

		System.Single single = Unity.Mathematics.math.length()

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalizesafe()
		ulong local15 = 0
		System.Single single2 = startPosition.z

		if ( > 0)
		    System.Single single3 = mapCollision.Result.CollisionNormal.y
		    single = single2

		    if (constant6 == 0)

		        if (constant12 != 0)
		            local15 += 1
		        endif
                
		        ulong local20 = 0
		        return local20
		    endif
            



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffHelpers
	static ProjectM.Tiles.MapCollisionFlags GetPositionCollisionFlag(TMapData mapData, Unity.Mathematics.float3 position, ProjectM.MapCollision mapCollision, System.Single maxHeightDiff, System.Boolean denyLowerHeight)
		ulong local5 = 0

		Unity.Mathematics.int2 mapTileOffset = mapData.MapTileOffset
		System.Single local14 =  * 0.5
		System.Single local16 =  * 0.5

		Unity.Mathematics.int2 mapSizeInTiles = mapData.MapSizeInTiles

		ProjectM.Tiles.TileMapCollisionMath.GetTileBoundsExclusive()

		if ( != local5)

		    ..ctor(local5, local5, local5, local5) //(Int32 minX, Int32 minY, Int32 maxX, Int32 maxY)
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
		    Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> collisionIntersections = collisionCheck.CollisionIntersections

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        if (local5 < boolean)

		            while (local5 < boolean)
		                local5 -= boolean
		                local5 -= boolean

		                System.Int32 tileIndexWidthMultiplier = mapData.TileIndexWidthMultiplier
		                System.Int32 local29 = tileIndexWidthMultiplier * local5
		                local29 += local5

		                System.Byte item = mapData.Item

		                ProjectM.Terrain.ChunkGameplayHeights item2 = mapData.Item
		                ulong local32 = 0

		                [instruction error - managed method being called is null]

		                if (collisionIntersections > maxHeightDiff)
                            goto INSN_181D85B6F
                        endif

		                if ( != 0)

		                    if (maxHeightDiff > collisionIntersections)
                                goto INSN_181D85B6F
                            endif
		                endif
                        

		                if (constant18 != 0)
                            goto INSN_181D85B5E
                        endif
		                local5 += 1
		                local5 += 1
		            endwhile
                    
		            goto INSN_181D85AED
                    

		            System.Boolean boolean2 = item.MoveNext(local32) //(CollisionIntersection& intersection)

		            if (boolean2 == False)
		            endif
                    

		            .Dispose()
		            ulong local37 = 0
		            return local37

		            INSN_181D85B5E:

		            .Dispose()

		            INSN_181D85B6F:
		        endif
                


