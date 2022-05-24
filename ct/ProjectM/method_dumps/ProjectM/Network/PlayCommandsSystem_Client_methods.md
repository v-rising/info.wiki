Type: PlayCommandsSystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client
	System.Void OnCreate()

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant12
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
		this._ServerDebugSettings = constant24

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		ulong local22 = 0
		this._WorldFrame = constant28
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local23 = 0
		this._MoveStopHits = local22
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local24 = 0
		this._DynamicCollisionCastResults = local23

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local24
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client
	System.Void OnUpdate()
		. = 18446744073709551614

		ProjectM.WorldFrame singleton = .GetSingleton()
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons _TilePolygons = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = this._TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = this._TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = this._TilePolygons.TriangleBottomRight

		Unity.Entities.World world = base.World

		ProjectM.CollisionDetectionSystem_Client orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionDetectionSystem_Client>()

		ProjectM.CollisionDetection collisionDetectionAndComplete = .GetCollisionDetectionAndComplete()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveStopTrigger> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.MoveStopTrigger>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.EntityCategory>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.MapCollision>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CollisionRadius> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.CollisionRadius>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.DynamicCollision>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.Immaterial>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileCollisionHistoryElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.TileCollisionHistoryElement>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileGameplayHeightsHistoryElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Network.TileGameplayHeightsHistoryElement>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.TileCollisionHistoryMetadataElement> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Network.TileCollisionHistoryMetadataElement>()
		  = bufferFromEntity3.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = bufferFromEntity4.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> bufferFromEntity5 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = bufferFromEntity5.

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.InputCommandStateHistoryBufferElement> bufferFromEntity6 = .GetBufferFromEntity<ProjectM.Network.InputCommandStateHistoryBufferElement>()
		  = bufferFromEntity6.
		ProjectM.CurveCollectionSystem _CurveCollection = this._CurveCollection

		[instruction error - managed method being called is null]
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()
		System.Boolean everyoneIsAdmin = smart.EveryoneIsAdmin
		System.Boolean _Initialized = smart._Initialized
		System.Boolean local85 = _Initialized == False
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings2 = this._ServerDebugSettings

		ProjectM.SyncedServerDebugSettings smart2 = ProjectM.SyncedServerDebugSettings.GetSmart()
		System.Boolean everyoneIsAdmin2 = smart2.EveryoneIsAdmin
		System.Boolean _Initialized2 = smart2._Initialized
		System.Boolean local93 = _Initialized2 == False
		Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> _MoveStopHits = this._MoveStopHits
		Unity.Collections.NativeList`1<ProjectM.CastResult> _DynamicCollisionCastResults = this._DynamicCollisionCastResults
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local113 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant110 != 0)
            goto INSN_1825AE8C1
        endif

		.WriteToDisplayClass()
		return
		throw new System.NullReferenceException()

		INSN_1825AE8C1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Network.PlayCommandsSystem_Client.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.PlayCommandsSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandDataProxy>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandBufferElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 8

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PlayCommandsSystem_Client
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002A8E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


