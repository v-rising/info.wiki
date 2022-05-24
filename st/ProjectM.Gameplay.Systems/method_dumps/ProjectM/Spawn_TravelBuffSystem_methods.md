Type: Spawn_TravelBuffSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem existingSystem = world.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem2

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
		ulong local13 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		this._Random = random
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int64 local3 = 640
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 424
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local7 = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local8 = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local9 = this._TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local10 = this._TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local11 = this._TilePolygons.TriangleBottomRight
		ProjectM.Terrain.TerrainManager local12 = this._TerrainManager
		ulong local13 = 0

		ProjectM.Terrain.TerrainChunkLookup local14 = .GetChunksAndComplete()
		ProjectM.CollisionSystem local15 = this._CollisionSystem
		ulong local16 = 0

		Unity.Physics.CollisionWorld local17 = local15.GetCollisionWorldAndComplete()
		Unity.Physics.Broadphase local18 = local17.Broadphase
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		Unity.Physics.Broadphase local19 = local17.Broadphase
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		  = local17.
		Unity.Mathematics.Random local20 = this._Random
		System.Int64 local21 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local22 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = local22.
		System.Int64 local23 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local24 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = local24.

		ProjectM.Tiles.TileMapCollisionMath/MapData local30 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local31 = local30._GetTileCollision
		  = local30.



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Spawn_TravelBuffSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		this._SpawnTravelBuffQuery = constant9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Spawn_TravelBuffSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant19 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant19' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[8]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TravelBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.LifeTime>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TravelBuffSpawn>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[6] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[7] = componentType8
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant46
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Spawn_TravelBuffSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000540$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


