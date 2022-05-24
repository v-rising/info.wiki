Type: TileCollisionHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileCollisionHelper
	static ProjectM.Tiles.TileMapCollisionMath/TilePolygons CreateLinePolygon()
		ulong local0 = 0

		..ctor()
		ulong local2 = 0

		[instruction error - managed method being called is null]
		local0.m_value = local2
		ulong local7 = 0

		[instruction error - managed method being called is null]
		local0. = local7
		ulong local9 = 0

		[instruction error - managed method being called is null]
		ulong local11 = 0
		local0. = local9
		ulong local14 = 0

		[instruction error - managed method being called is null]
		local0. = local14

		..ctor(3, 4, local11) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		[instruction error - managed method being called is null]
		local0.m_value = constant7

		[instruction error - managed method being called is null]
		ulong local21 = 0
		local0. = constant7
		ulong local23 = 0

		[instruction error - managed method being called is null]
		local0. = local23

		..ctor(3, 4, local21) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		[instruction error - managed method being called is null]
		local0.m_value = constant7
		ulong local30 = 0

		[instruction error - managed method being called is null]
		ulong local31 = 0
		local0. = local30
		ulong local34 = 0

		[instruction error - managed method being called is null]
		local0. = local34

		..ctor(3, 4, local31) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		[instruction error - managed method being called is null]
		local0.m_value = constant7
		ulong local40 = 0

		[instruction error - managed method being called is null]
		ulong local41 = 0
		local0. = local40

		[instruction error - managed method being called is null]
		local0. = constant7

		..ctor(3, 4, local41) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		[instruction error - managed method being called is null]
		local0.m_value = constant7
		ulong local50 = 0

		[instruction error - managed method being called is null]
		local0. = local50
		ulong local54 = 0

		[instruction error - managed method being called is null]
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		local0. = local54
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileCollisionHelper
	static ProjectM.Tiles.TileMapCollisionMath/MapData CreateMapData(ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons, ProjectM.Terrain.TerrainChunkLookup terrainChunks, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> getTileCollision, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> getGameplayHeights)
		  = terrainChunks.
		  = terrainChunks.
		  = terrainChunks.
		  = terrainChunks.
		  = getGameplayHeights.

		tilePolygons..ctor()
		return tilePolygons



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileCollisionHelper
	static ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData CreateSnapshotMapData(Unity.Collections.NativeSlice`1<System.Byte> collision, Unity.Collections.NativeSlice`1<ProjectM.Terrain.ChunkGameplayHeights> gameplayHeights, ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons, Unity.Mathematics.int2 snapshotMapTileOffset)
		System.Int32 120 = 120
		  = snapshotMapTileOffset.
		  = snapshotMapTileOffset.
		  = snapshotMapTileOffset.
		  = snapshotMapTileOffset.

		collision..ctor()
		return collision



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileCollisionHelper
	static Unity.Mathematics.float2 SolveSlideCollision(ProjectM.Tiles.TileMapCollisionMath/MapData mapData, Unity.Mathematics.float2 startPosiion, Unity.Mathematics.float2 endPosition, System.Single radius, ProjectM.Tiles.TileMapCollisionMath/CollisionData collisionData, System.Boolean useTriangles, System.Boolean& insideBounds)
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local8 = mapData._GetTileCollision
		  = mapData.



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileCollisionHelper
	static Unity.Mathematics.float2 SolveSlideCollision(ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData mapData, Unity.Mathematics.float2 startPosiion, Unity.Mathematics.float2 endPosition, System.Single radius, ProjectM.Tiles.TileMapCollisionMath/CollisionData collisionData, System.Boolean useTriangles, System.Boolean& insideBounds)
		Unity.Collections.NativeSlice`1<ProjectM.Terrain.ChunkGameplayHeights> gameplayHeights = mapData.GameplayHeights
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = mapData.TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = mapData.TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = mapData.TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = mapData.TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = mapData.TilePolygons.TriangleBottomRight

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.TileCollisionHelper.SolveSlideCollision<ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData, ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData/CollisionCheck>()
		return float2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileCollisionHelper
	static Unity.Mathematics.float2 SolveSlideCollision(TMapData mapData, Unity.Mathematics.float2 startPosition, Unity.Mathematics.float2 endPosition, System.Single radius, ProjectM.Tiles.TileMapCollisionMath/CollisionData collisionData, System.Boolean useTriangles, System.Boolean& insideBounds)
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

		if ( != 0)

		    if (float2 != 0)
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

		        if (float2 != 0)
                    goto INSN_181D7FD42
                endif

		        if ( == float2)
                    goto INSN_181D7FD42
                endif
		    endif
            

		    System.Single single = Unity.Mathematics.math.length()

		    System.Single single2 = Unity.Mathematics.math.length()

		    if ( != float2)
                goto INSN_181D7FA8A
            endif

		    if ( == float2)
                goto INSN_181D7FAB7
            endif

		    INSN_181D7FA8A:

		    Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalize()

		    INSN_181D7FAB7:
		      = float2.
		    Unity.Mathematics.float2.zero = constant15
		      = .
		      = .
		    . = constant14
		      = .
		    . = constant15
		      = .
		    . = constant14
		      = .
		    . = constant15
		      = .
		    . = constant14
		      = .
		    . = constant15
		      = .
		    . = constant14
		      = .
		    . = constant15
		      = .
		    . = constant14
		    . = constant15
		      = float2.

		    if (constant19 == 0)
                goto INSN_181D7FCF2
            endif

		    if (constant21 == 0)
                goto INSN_181D7FD42
            endif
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

		    if (constant21 == 0)
                goto INSN_181D7FCED
            endif

		    INSN_181D7FCED:

		    if ( != 0)
                goto INSN_181D7FD42
            endif
		endif
        
		return float2

		INSN_181D7FD42:


