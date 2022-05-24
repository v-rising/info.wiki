Type: UpdateLineOfSightTileSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateLineOfSightTileSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem2 = world2.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem2
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 4 = 4

		..ctor(0x19000, 4, local8) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._CurrentChunkLayerTracker = local7

		Unity.Entities.World world3 = base.World

		ProjectM.DirtyTileBoundsManager existingSystem3 = world3.GetExistingSystem<ProjectM.DirtyTileBoundsManager>()
		this._DirtyTileBoundsManager = existingSystem3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateLineOfSightTileSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateLineOfSightTileSystem
	System.Void OnUpdate()
		ProjectM.Terrain.TerrainManager local1 = this._TerrainManager
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Terrain.TerrainChunkLookup local4 = .GetChunksAsync()
		ProjectM.Tiles.TileModelSpatialLookupMap local5 = this._TileModelSpatialLookupMap
		ulong local6 = 0

		ProjectM.Tiles.SpatialLookupParams local7 = .GetLookupParamsAsync()
		ProjectM.DirtyTileBoundsManager local8 = this._DirtyTileBoundsManager
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> local9 = local7.BoundsType
		Unity.Entities.LookupCache local10 = local7.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> local11 = local7.DestroyType
		Unity.Entities.LookupCache local12 = local7.DestroyType.m_Cache
		System.Int64 local13 = 4

		Unity.Collections.NativeList`1<ProjectM.BoundsMinMax> local14 = .GetMergedDirtyTileBoundsAsync()
		ulong local15 = 0

		Unity.Jobs.JobHandle local16 = .Dependency

		[instruction error - managed method being called is null]
		ulong local17 = 0

		[instruction error - managed method being called is null]
		ulong local20 = 0

		base.set_Dependency()
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileModelLayerEnum> local22 = this._CurrentChunkLayerTracker
		ulong local23 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> local24 = base.GetBufferFromEntity<ProjectM.Terrain.ChunkLineOfSight>()
		System.Int64 local25 = 1
		  = local24.

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedLineOfSightTiles> local26 = base.GetBufferFromEntity<ProjectM.Tiles.BakedLineOfSightTiles>()
		System.Int64 local27 = 1
		  = local26.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> local28 = base.GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		System.Int64 local29 = 1
		Unity.Entities.LookupCache local30 = local28.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local31 = base.GetComponentDataFromEntity<ProjectM.TileData>()
		Unity.Entities.LookupCache local32 = local31.m_Cache
		System.Int64 local33 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.TileModel> local34 = base.GetComponentDataFromEntity<ProjectM.Tiles.TileModel>()
		System.Int64 local35 = 1
		Unity.Entities.LookupCache local36 = local34.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> local37 = base.GetComponentDataFromEntity<ProjectM.TilePosition>()
		System.Int64 local38 = 1
		Unity.Entities.LookupCache local39 = local37.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> local40 = base.GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		System.Int64 local41 = 1
		Unity.Entities.LookupCache local42 = local40.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.BakedLineOfSightTileDataBoundsRef> local43 = base.GetComponentDataFromEntity<ProjectM.Tiles.BakedLineOfSightTileDataBoundsRef>()
		ulong local44 = 0
		Unity.Entities.LookupCache local45 = local43.m_Cache

		Unity.Jobs.JobHandle local46 = base.Dependency
		System.Int32 3 = 3



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateLineOfSightTileSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateLineOfSightTileSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


