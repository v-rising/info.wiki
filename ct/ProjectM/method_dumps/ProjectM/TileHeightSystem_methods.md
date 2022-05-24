Type: TileHeightSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TileHeightSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem2 = world2.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.DirtyTileBoundsManager existingSystem3 = world3.GetExistingSystem<ProjectM.DirtyTileBoundsManager>()
		this._DirtyTileBoundsManager = existingSystem3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TileHeightSystem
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

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTerrainHeights> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.ChunkTerrainHeights>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkBaseTerrainHeights> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Terrain.ChunkBaseTerrainHeights>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = bufferFromEntity3.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkBaseGameplayHeights> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.Terrain.ChunkBaseGameplayHeights>()
		  = bufferFromEntity4.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TileData>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.TilePosition>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity6 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()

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

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.TileHeightSystem/UpdateTileHeightJob>()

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

	Declaring Type: ProjectM.TileHeightSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TileHeightSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


