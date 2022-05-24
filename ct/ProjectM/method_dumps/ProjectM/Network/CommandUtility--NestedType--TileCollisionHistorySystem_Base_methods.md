Type: TileCollisionHistorySystem_Base


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility/TileCollisionHistorySystem_Base
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world2.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant14
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this._TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this._TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this._TilePolygons.TriangleBottomLeft = triangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this._TilePolygons.TriangleBottomRight = triangleBottomRight

		Unity.Entities.World world3 = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world3) //(World world)
		this._IsServer = isServerWorld
		ulong local17 = 0

		..ctor()
		this._UsersInCollision = local17

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant22
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility/TileCollisionHistorySystem_Base
	System.Void OnDestroy()
		throw new System.MissingMethodException()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility/TileCollisionHistorySystem_Base
	System.Void OnUpdate()
		ulong local1 = 0
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAsync = .GetChunksAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = this._TileModelSpatialLookupMap

		ProjectM.Tiles.SpatialLookupParams lookupParamsAsync = this.GetLookupParamsAsync()

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> bufferFromEntity = base.GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> bufferFromEntity2 = base.GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = bufferFromEntity2.

		ProjectM.WorldFrame singleton = .GetSingleton()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Jobs.JobHandle dependency2 = .Dependency

		.ScheduleTimeInitialize()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.

		if (_TileModelSpatialLookupMap == 0)
		      = dependency2.
		      = dependency2.
		      = dependency2.
		      = dependency2.
		      = dependency2.

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Network.CommandUtility/TileCollisionHistorySystem_Base/<>c__DisplayClass_OnUpdate_LambdaJob0>()

		    base.set_Dependency()
		    ProjectM.Terrain.TerrainManager _TerrainManager2 = this._TerrainManager

		    Unity.Jobs.JobHandle dependency3 = .Dependency

		    _TerrainManager2.AddInputJobHandle()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility/TileCollisionHistorySystem_Base
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility/TileCollisionHistorySystem_Base
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Network.CommandUtility/TileCollisionHistorySystem_Base.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility/TileCollisionHistorySystem_Base
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[7]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandDataProxy>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.TileCollisionHistoryElement>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.TileGameplayHeightsHistoryElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.TileCollisionHistoryMetadataElement>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.TileDisabledCollisionHistoryElement>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[6] = componentType7
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.IsConnected>()
		local12[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.LocalUser>()
		local12[1] = componentType9
		entityQueryDesc.Any = local12

		[instruction error - managed method being called is null]
		componentSystem. = constant53
		return componentSystem
		throw new System.NullReferenceException()


