Type: TeleportPlayersOutOfCollisionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem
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

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem
	System.Void OnUpdate()
		ulong local1 = 0
		System.Int64 local2 = 272
		ulong local3 = 0
		System.Int64 local4 = 176
		ulong local5 = 0

		ProjectM.ServerHostSettings local6 = ProjectM.SettingsManager.ServerHostSettings

		if (local6.UseTeleportPlayersOutOfCollisionFix != False)
		    System.Int64 local7 = 1

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local8 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		    System.Int64 local9 = 1
		      = local8.

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local10 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		    ProjectM.Terrain.TerrainManager local11 = this._TerrainManager
		      = local10.
		    ulong local12 = 0

		    ProjectM.Terrain.TerrainChunkLookup local13 = .GetChunksAndComplete()
		    ProjectM.Tiles.TileMapCollisionMath/TilePolygons local14 = this._TilePolygons
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local16 = this._TilePolygons.TriangleTopRight
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local18 = this._TilePolygons.TriangleTopLeft
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local19 = this._TilePolygons.TriangleBottomRight
		    Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local20 = this._TilePolygons.TriangleBottomLeft

		    ProjectM.Tiles.TileMapCollisionMath/MapData local22 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		    ulong local23 = 0
		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local24 = local22._GetTileCollision
		      = local22.



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.TeleportPlayersOutOfCollisionSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportPlayersOutOfCollisionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.LastTranslation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PlayerCharacter>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapCollision>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.IsSpellControlled>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()


