Type: GetPlacementForEntityWork


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.GetPlacementForEntityWork
	static ProjectM.Tiles.GetPlacementForEntityWork/Result GetMergedPlacement(Unity.Entities.EntityManager entityManager, Unity.Entities.ComponentSystemBase componentSystemBase, Unity.Entities.Entity entity, ProjectM.BoundsMinMax worldBounds, System.Boolean isPrefabEntity, Unity.Mathematics.int2 prefabTileOffset, ProjectM.Tiles.TileRotation prefabTileRotation)
		ulong local7 = 0

		..ctor()

		Unity.Entities.World world = entity.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()

		ProjectM.NestedEntitiesHelpers.TryGetNestedEntitiesWith<ProjectM.TilePlacementTag>()

		System.Int32 totalTiles = worldBounds.GetTotalTiles()

		..ctor()

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPlacementTiles> bufferFromEntity = .GetBufferFromEntity<ProjectM.Tiles.BakedPlacementTiles>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPlacementTilesBounds> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Tiles.BakedPlacementTilesBounds>()
		  = bufferFromEntity2.

		Unity.Collections.NativeArray`1<T> nativeArray = .ToArray(local7) //(Allocator allocator)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.TilePosition>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TileData>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 3 = 3

		..ctor(local35, 3) //(Int32 capacity, Allocator allocator)
		  = local36.
		System.Int32 128 = 128

		if (existingSystem == 0)

		    Unity.Jobs.IJobExtensions.Run<ProjectM.Tiles.GetPlacementInAreaWork/MergePlacementDataJob>(local36) //(T jobData)

		    .Dispose()
		    throw new System.MissingMethodException()

		    .Dispose()
		    entityManager.m_EntityDataAccess = constant62
		    entityManager. = local7
		    return entityManager
		    throw new System.NullReferenceException()


