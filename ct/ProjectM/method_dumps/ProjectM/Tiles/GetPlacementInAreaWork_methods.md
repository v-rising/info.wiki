Type: GetPlacementInAreaWork


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.GetPlacementInAreaWork
	static ProjectM.Tiles.GetPlacementInAreaWork/Result CreateAndRunJobs(Unity.Entities.ComponentSystemBase systemBase, ProjectM.Tiles.TileModelSpatialLookupMap lookupMapSystem, ProjectM.BoundsMinMax areaWorldBounds, Unity.Entities.Entity entityToExclude)
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.BoundsMinMax boundsMinMax = ProjectM.Tiles.TileUtility.MapBounds()

		ProjectM.BoundsMinMax boundsMinMax2 = ProjectM.BoundsMinMax.Intersection()

		System.Int32 totalTiles = .GetTotalTiles()

		if (totalTiles > 0)
		    System.Int32 1 = 1
		    System.Int32 3 = 3

		    ..ctor(totalTiles, 3, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		endif
        

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = .GetEntities()

		Unity.Entities.EntityManager entityManager = areaWorldBounds.EntityManager

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_18353E87F
        endif

		Unity.Entities.Entity item = .Item

		System.Boolean boolean = .HasComponent<ProjectM.IsPreviewingPlacement>(item) //(Entity entity)

		if (boolean != False)
            goto INSN_18353E862
        endif

		[instruction error - managed method being called is null]

		if (boolean == False)
            goto INSN_18353E878
        endif

		INSN_18353E862:

		.RemoveAtSwapBack(local5) //(Int32 index)

		INSN_18353E878:
		local5 += 1

		INSN_18353E87F:

		System.Int32 length2 = .Length

		if (length2 == 0)
            goto INSN_18353EB4A
        endif

		System.Int32 totalTiles2 = .GetTotalTiles()

		..ctor()

		Unity.Entities.World world = lookupMapSystem.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = world.GetChunksAndComplete()

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPlacementTiles> bufferFromEntity = world.GetBufferFromEntity<ProjectM.Tiles.BakedPlacementTiles>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPlacementTilesBounds> bufferFromEntity2 = world.GetBufferFromEntity<ProjectM.Tiles.BakedPlacementTilesBounds>()
		  = bufferFromEntity2.

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity = world.GetComponentDataFromEntity<ProjectM.TilePosition>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity2 = world.GetComponentDataFromEntity<ProjectM.TileData>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity3 = world.GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity3.m_Cache
		Unity.Mathematics.int2 zero = Unity.Mathematics.int2.zero
		Unity.Mathematics.int2 zero2 = Unity.Mathematics.int2.zero
		  = .
		zero. = zero2
		  = .
		zero. = m_Cache
		  = .
		zero. = zero2
		  = .
		zero. = m_Cache
		  = .
		zero. = zero2
		  = .
		zero. = m_Cache
		  = .
		zero. = zero2
		zero. = m_Cache

		if (existingSystem != 0)
            goto INSN_18353EA90
        endif
		Unity.Mathematics.int2 zero3 = Unity.Mathematics.int2.zero
		zero.x = zero3

		Unity.Jobs.IJobExtensions.Run<ProjectM.Tiles.GetPlacementInAreaWork/MergePlacementDataJob>()

		.Dispose()
		systemBase. = local14
		systemBase.m_StatePtr = local4
		systemBase. = 
		return systemBase

		INSN_18353EB4A:

		.Dispose()
		systemBase. = local14
		systemBase.m_StatePtr = local4
		systemBase. = local14
		throw new System.NullReferenceException()


