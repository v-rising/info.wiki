Type: FlyLastValidPositionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem2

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

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant16
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int64 local3 = 744
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 684
		ProjectM.Terrain.TerrainManager local9 = this._TerrainManager
		ulong local10 = 0

		ProjectM.Terrain.TerrainChunkLookup local11 = .GetChunksAndComplete()
		System.Int64 local12 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local13 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = local13.
		System.Int64 local14 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local15 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = local15.
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local19 = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local20 = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local21 = this._TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local22 = this._TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local23 = this._TilePolygons.TriangleBottomRight

		ProjectM.Tiles.TileMapCollisionMath/MapData local25 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local26 = local25._GetTileCollision
		  = local25.



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CanFly>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>FlyLastValidPositionSystem_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FlyLastValidPositionSystem", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FlyLastValidPositionSystem_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFlyLastValidPositionSystem_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CanFly>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem
	static System.Void Initialize$<>c__DisplayClass_FlyLastValidPositionSystem_RunWithoutJobSystem_0000074B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


