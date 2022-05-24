Type: TileCollisionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TileCollisionSystem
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

	Declaring Type: ProjectM.TileCollisionSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TileCollisionSystem
	System.Void OnUpdate()
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager
		ulong local2 = 0

		ProjectM.Terrain.TerrainChunkLookup chunksAsync = .GetChunksAsync()
		ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = this._TileModelSpatialLookupMap

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TileBounds>()
		ProjectM.DirtyTileBoundsManager _DirtyTileBoundsManager = this._DirtyTileBoundsManager
		ulong local16 = 0

		Unity.Collections.NativeList`1<ProjectM.BoundsMinMax> mergedDirtyTileBoundsAsync = .GetMergedDirtyTileBoundsAsync()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedCollisionTiles> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Tiles.BakedCollisionTiles>()
		  = bufferFromEntity2.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TileData>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.TileModel> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Tiles.TileModel>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.TilePosition>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity7 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.BakedCollisionTilesBoundsRef> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.Tiles.BakedCollisionTilesBoundsRef>()

		Unity.Jobs.JobHandle dependency3 = .Dependency
		System.Int32 3 = 3
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.

		if (_DirtyTileBoundsManager == 0)

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.TileCollisionSystem/UpdateTileCollision>()

		    base.set_Dependency()
		    ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap2 = this._TileModelSpatialLookupMap

		    Unity.Jobs.JobHandle dependency4 = .Dependency

		    [instruction error - managed method being called is null]
		    _TileModelSpatialLookupMap2._InputJobHandle = constant83
		    ProjectM.DirtyTileBoundsManager _DirtyTileBoundsManager2 = this._DirtyTileBoundsManager

		    Unity.Jobs.JobHandle dependency5 = .Dependency

		    _DirtyTileBoundsManager2.AddInputJobHandle()
		    ProjectM.Terrain.TerrainManager _TerrainManager2 = this._TerrainManager

		    Unity.Jobs.JobHandle dependency6 = .Dependency

		    _TerrainManager2.AddInputJobHandle()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TileCollisionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TileCollisionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


