Type: JumpFromCliffsTriggerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem
	System.Void OnCreate()

		if (constant1 == 0)
		endif
        

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant9
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this._TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this._TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this._TilePolygons.TriangleBottomLeft = triangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this._TilePolygons.TriangleBottomRight = triangleBottomRight

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.DestroyBarrier existingSystem3 = world3.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.CollisionSystem orCreateSystem = world5.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem
	System.Void OnUpdate()
		ulong local1 = 0
		System.Int64 local2 = 0x480
		ulong local3 = 0
		System.Int64 local4 = 880
		ProjectM.Terrain.TerrainManager local5 = this._TerrainManager
		ulong local6 = 0

		ProjectM.Terrain.TerrainChunkLookup local7 = .GetChunksAndComplete()
		System.Int64 local8 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local9 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		System.Int64 local10 = 1
		  = local9.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local11 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = local11.
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local15 = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local17 = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local18 = this._TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local19 = this._TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local20 = this._TilePolygons.TriangleBottomRight

		ProjectM.Tiles.TileMapCollisionMath/MapData local21 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		ulong local22 = 0
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local23 = local21._GetTileCollision
		  = local21.



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem
	static System.Boolean TryFindLandingPosition(Unity.Mathematics.float2 startPosition, System.Single startHeight, Unity.Mathematics.float2 dir, System.Single speed, ProjectM.JumpFromCliffsTravelBuff& jumpFromCliffsTravelBuff, ProjectM.MapCollision& mapCollision, TMapData& mapData, Unity.Mathematics.float2& result)
		startHeight = speed

		System.Single single = startPosition.Evaluate(startHeight) //(Single t)
		startHeight = speed

		System.Single single2 = startPosition.Evaluate(startHeight) //(Single t)
		ulong local12 = 0
		ulong local13 = 0

		if (single2 > local13)

		    if ( == 0)
		        System.Single local19 =  * 0.5
		        single2 = local19
		        System.Single local20 = single2 * 0.017453292
		        local20 = single2
		        single2 = local20

		        System.Single single3 = Unity.Mathematics.math.min(25, single2) //(Single x, Single y)
		        single2 = single3

		        if (single2 > local13)
		              =  * .
		            single3 = speed
		              = speed * .

		            Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalizesafe()

		            System.Single single4 = ProjectM.JumpFromCliffsTriggerSystem.Angle()

		            if (single4 <= local19)

		                if (float2 != 0)
                            goto INSN_1839D27D6
                        endif

		                if (float2 != 0)
                            goto INSN_1839D27D6
                        endif
		                local12 += 1

		                if (single2 <= local13)
		                endif
                        
		                local12 += 1
		                single4 = single2

		                if (single4 <= local13)
                            goto INSN_1839D27E6
                        endif
		            endif
                    
		        endif
                
		    else
		        ulong local34 = 0
		    endif
            
		    return local34



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem
	static System.Single Angle(Unity.Mathematics.float2 from, Unity.Mathematics.float2 to)

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalizesafe()

		Unity.Mathematics.float2 float22 = Unity.Mathematics.math.normalizesafe()
		  = float22 * .
		  =  * .

		[instruction error - managed method being called is null]

		if (float22 == 0)
		endif
        

		System.Boolean isNaN = System.Single.IsNaN(1) //(Single f)

		if (isNaN != False)
            goto INSN_182A7A94E
        endif

		INSN_182A7A94E:
		System.Single local11 =  * 57.29578
		return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem
	static System.Boolean IsValidLandingPosition(TMapData mapData, Unity.Mathematics.float2 position, ProjectM.MapCollision& mapCollision, Unity.Mathematics.float2 fromPosition, System.Single fromHeight, System.Single speed, ProjectM.JumpFromCliffsTravelBuff& jumpFromCliffsTravelBuff)
		System.Int32 104 = 104
		ulong local8 = 0
		ulong local9 = 0

		Unity.Mathematics.int2 mapTileOffset = mapData.MapTileOffset
		  = .
		  = .

		mapData..ctor()
		System.Int64 local15 = 0x3200

		mapData..ctor(0.5, local15, local15) //(Single cellSize, Int32 gridSizeX, Int32 gridSizeY)

		mapData.InitializeTraversal()

		Unity.Mathematics.int2 xY = mapData.XY

		ProjectM.Terrain.ChunkTileCollision chunkTileCollision = mapData.Step(xY) //(int2 worldTile)

		if (chunkTileCollision <= 2)

		    System.Boolean boolean = mapData.UpdateTraversal()

		    if (boolean == False)

		        Unity.Mathematics.int2 mapSizeInTiles = mapData.MapSizeInTiles

		        ProjectM.Tiles.TileMapCollisionMath.GetTileBoundsExclusive()

		        if ( == local9)
                    goto INSN_1839D22A3
                endif

		        ..ctor(local9, local9, local9, local9) //(Int32 minX, Int32 minY, Int32 maxX, Int32 maxY)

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

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_1839D2223
                endif

		        if (mapCollision >= boolean2)
                    goto INSN_1839D220B
                endif

		        while (mapCollision < boolean2)
		            mapCollision -= boolean2
		            mapCollision -= boolean2

		            System.Int32 tileIndexWidthMultiplier = mapData.TileIndexWidthMultiplier
		            System.Int32 local37 = tileIndexWidthMultiplier * tileIndexWidthMultiplier
		            local37 += mapCollision

		            System.Byte item = mapData.Item

		            ProjectM.Terrain.ChunkGameplayHeights item2 = mapData.Item

		            [instruction error - managed method being called is null]

		            System.Single single = .Evaluate()

		            System.Single single2 = .Evaluate()

		            if ( > collisionIntersections)
		            else
		            endif
                    
		            System.Boolean local48 = item != constant29
		            System.Int64 local49 = 1

		            if (position != single2)
                        goto INSN_1839D2294
                    endif
		            mapCollision += 1
		            mapCollision += 1
		        endwhile
                
		        goto INSN_1839D21F8
                

		        System.Boolean boolean3 = local49.MoveNext()

		        if (boolean3 == False)

		            INSN_1839D2223:

		            local49.Dispose()
		            System.Int64 local53 = 1
		            return local53

		            INSN_1839D2294:

		            local49.Dispose()
		        endif
                



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.JumpFromCliffsTriggerSystem.<>GetEntityQuery_ForJumpFromCliffsTriggerJob_From()
		this.<>JumpFromCliffsTriggerJob_entityQuery = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForJumpFromCliffsTriggerJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.JumpFromCliffs>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Velocity>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapCollision>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.IsSpellControlled>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityInput>()
		local4[5] = componentType6
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant40
		return componentSystem
		throw new System.NullReferenceException()


