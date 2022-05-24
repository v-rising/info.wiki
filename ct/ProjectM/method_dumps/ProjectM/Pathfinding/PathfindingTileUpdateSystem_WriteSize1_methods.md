Type: PathfindingTileUpdateSystem_WriteSize1


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.DirtyTileBoundsManager existingSystem2 = world2.GetExistingSystem<ProjectM.DirtyTileBoundsManager>()
		this._DirtyTileBoundsManager = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem3 = world3.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem3
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 4 = 4

		..ctor(0x19000, 4, local11) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		ulong local13 = 0
		ulong local14 = 0
		this._CurrentChunkLayerTracker = local10
		System.Int32 4 = 4

		..ctor(0x19000, 4, local14) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._WrittenTiles = local13
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1
	System.Void OnDestroy()
		throw new System.MissingMethodException()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1
	System.Void OnUpdate()
		ProjectM.Terrain.TerrainManager local1 = this._TerrainManager
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Terrain.TerrainChunkLookup local4 = .GetChunksAsync()
		ProjectM.Tiles.TileModelSpatialLookupMap local5 = this._TileModelSpatialLookupMap
		ulong local6 = 0

		ProjectM.Tiles.SpatialLookupParams local7 = .GetLookupParamsAsync()
		ulong local8 = 0
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> local9 = local7.BoundsType
		Unity.Entities.LookupCache local10 = local7.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> local11 = local7.DestroyType
		Unity.Entities.LookupCache local12 = local7.DestroyType.m_Cache

		Unity.Jobs.JobHandle local13 = .Dependency

		[instruction error - managed method being called is null]
		ulong local15 = 0

		base.set_Dependency()
		ProjectM.DirtyTileBoundsManager local17 = this._DirtyTileBoundsManager
		System.Int64 local18 = 3

		Unity.Collections.NativeList`1<ProjectM.BoundsMinMax> local19 = this.GetMergedDirtyTileBoundsAsync()
		ulong local20 = 0

		Unity.Jobs.JobHandle local21 = base.Dependency
		ulong local22 = 0

		[instruction error - managed method being called is null]
		ulong local24 = 0

		base.set_Dependency()
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileModelLayerEnum> local26 = this._CurrentChunkLayerTracker
		ulong local27 = 0
		Unity.Collections.NativeArray`1<System.Boolean> local28 = this._WrittenTiles

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPathfindingTileData> local29 = base.GetBufferFromEntity<ProjectM.Tiles.BakedPathfindingTileData>()
		ulong local30 = 0
		  = local29.

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement1> local31 = base.GetBufferFromEntity<ProjectM.Pathfinding.PathfindingTerrainDataElement1>()
		System.Int64 local32 = 1
		  = local31.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> local33 = base.GetComponentDataFromEntity<ProjectM.TilePosition>()
		System.Int64 local34 = 1
		Unity.Entities.LookupCache local35 = local33.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local36 = base.GetComponentDataFromEntity<ProjectM.TileData>()
		System.Int64 local37 = 1
		Unity.Entities.LookupCache local38 = local36.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.TileModel> local39 = base.GetComponentDataFromEntity<ProjectM.Tiles.TileModel>()
		Unity.Entities.LookupCache local40 = local39.m_Cache
		System.Int64 local41 = 1

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> local42 = base.GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		System.Int64 local43 = 1
		Unity.Entities.LookupCache local44 = local42.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.BakedPathfindingTileDataBoundsRef> local45 = base.GetComponentDataFromEntity<ProjectM.Tiles.BakedPathfindingTileDataBoundsRef>()
		ulong local46 = 0
		Unity.Entities.LookupCache local47 = local45.m_Cache

		Unity.Jobs.JobHandle local48 = base.Dependency
		System.Int32 3 = 3



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTileUpdateSystem_WriteSize1
	System.Void OnCreateForCompiler()

		base..ctor()
		return


