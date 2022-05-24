Type: AimPreviewTargetAoeSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem2

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant13
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this._TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this._TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this._TilePolygons.TriangleBottomLeft = triangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this._TilePolygons.TriangleBottomRight = triangleBottomRight

		Unity.Entities.World world3 = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem3 = world3.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int64 local3 = 512
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 440
		ulong local7 = 0

		System.Boolean local8 = ProjectM.AimPreviewUtility.AimPreviewsEnabled

		if (local8 != False)
		    ProjectM.CollisionSystem local9 = this._CollisionSystem
		    ulong local10 = 0

		    Unity.Physics.CollisionWorld local11 = local9.GetCollisionWorldAndComplete()
		    Unity.Physics.Broadphase local12 = local11.Broadphase
		      = local11.
		      = local11.
		      = local11.
		      = local11.
		      = local11.
		      = local11.
		    Unity.Physics.Broadphase local13 = local11.Broadphase
		      = local11.
		      = local11.
		      = local11.
		      = local11.
		      = local11.
		    ProjectM.Tiles.TileMapCollisionMath/TilePolygons local14 = this._TilePolygons
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local15 = this._TilePolygons.TriangleTopLeft
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local16 = this._TilePolygons.TriangleTopRight
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local17 = this._TilePolygons.TriangleBottomLeft
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local18 = this._TilePolygons.TriangleBottomRight
		    ProjectM.Terrain.TerrainManager local19 = this._TerrainManager
		    ulong local20 = 0

		    ProjectM.Terrain.TerrainChunkLookup local21 = .GetChunksAndComplete()
		    System.Int64 local22 = 1

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local23 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		      = local23.
		    System.Int64 local24 = 1

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local25 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		      = local25.

		    ProjectM.Tiles.TileMapCollisionMath/MapData local31 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local32 = local31._GetTileCollision
		      = local31.



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem
	System.Void OnCreateForCompiler()

		if (constant1 == 0)
		endif
        

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AimPreviewTargetAoE>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local5[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AimPreview>()
		local5[2] = componentType3
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant32 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant32' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.AimPreviewTargetAoeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AimPreviewTargetAoE>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AimPreview>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()


