Type: PlayCommandsSystem_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server
	System.Void OnCreate()
		ulong local1 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local1

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant15
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this._TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this._TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this._TilePolygons.TriangleBottomLeft = triangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this._TilePolygons.TriangleBottomRight = triangleBottomRight

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.CurveCollectionSystem orCreateSystem3 = world3.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollection = orCreateSystem3

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant27

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		ulong local23 = 0
		this._WorldFrame = constant31
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local24 = 0
		this._MoveStopHits = local23
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._DynamicCollisionCastResults = local24
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int64 local2 = 0x568
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local5 = 0x428
		ProjectM.Terrain.TerrainManager local6 = this._TerrainManager
		ulong local7 = 0

		ProjectM.Terrain.TerrainChunkLookup local8 = .GetChunksAndComplete()
		ulong local9 = 0

		Unity.Core.TimeData local10 = base.Time
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local11 = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local12 = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local13 = this._TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local14 = this._TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local15 = this._TilePolygons.TriangleBottomRight
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local16 = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local17 = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local18 = this._TilePolygons.TriangleTopRight
		System.Int64 local19 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local20 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = local20.
		System.Int64 local21 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local22 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = local22.

		ProjectM.Tiles.TileMapCollisionMath/MapData local27 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local28 = local27._GetTileCollision
		  = local27.



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Network.PlayCommandsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.PlayCommandsSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandDataProxy>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandBufferElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002A7D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


