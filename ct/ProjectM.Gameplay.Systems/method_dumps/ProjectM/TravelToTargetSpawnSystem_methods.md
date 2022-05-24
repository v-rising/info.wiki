Type: TravelToTargetSpawnSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem
	System.Void OnCreate()

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant5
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
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int64 local3 = 400
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 176
		ProjectM.Terrain.TerrainManager local7 = this._TerrainManager
		ulong local8 = 0

		ProjectM.Terrain.TerrainChunkLookup local9 = .GetChunksAndComplete()
		System.Int64 local10 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local11 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = local11.
		System.Int64 local12 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local13 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = local13.
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local17 = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local18 = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local19 = this._TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local20 = this._TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local21 = this._TilePolygons.TriangleBottomRight

		ProjectM.Tiles.TileMapCollisionMath/MapData local23 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local24 = local23._GetTileCollision
		  = local23.



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.TravelToTargetSpawnSystem.<>GetEntityQuery_ForSetupTravels_From()
		this.<>SetupTravels_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.TravelToTargetSpawnSystem/ProjectM.<>c__DisplayClass_SetupTravels.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetupTravels", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetupTravels_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetupTravels_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TravelToTarget>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellTarget>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSpawnSystem
	static System.Void Initialize$<>c__DisplayClass_SetupTravels_RunWithoutJobSystem_0000058C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


