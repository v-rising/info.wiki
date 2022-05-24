Type: ShowPathfindingDebugGridSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowPathfindingDebugGridSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ShowPathfindingDebugGrid>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.DrawGrid>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._NewPreviewQuery = constant23
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<ProjectM.ShowPathfindingDebugGrid>()
		local5[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ShowPathfindingDebugGridSystem/ShowPathfindingDebugGridActive>()
		local5[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DrawGrid>()
		local5[2] = componentType5

		[instruction error - managed method being called is null]
		this._CleanupPreviewQuery = constant34
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiDebugDraw>()
		local10[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local10[1] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Pathfinding.LastPathRequest>()
		local10[2] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowPathfindingDebugGrid>()
		local10[3] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowPathfindingDebugGridSystem/ShowPathfindingDebugGridActive>()
		local10[4] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DrawGrid>()
		local10[5] = componentType11

		[instruction error - managed method being called is null]
		this._ActivePreviewQuery = constant51
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowPathfindingDebugGridSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		while (local3 < )

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGrid>()

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowPathfindingDebugGridSystem/ShowPathfindingDebugGridActive>()

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGridBuffer>()
		    ulong local13 = 0

		    ..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		    .AddComponents()
		    local3 += 1
		endwhile
        
		local3 += 1
		ulong local16 = 0
		throw new System.MissingMethodException()

		if (local3 != 0)
            goto INSN_183BBC7CB
        endif

		if (local3 == 0)
            goto INSN_183BBC217
        endif
		System.Int32 -1 = 4294967295

		INSN_183BBC217:
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		while (local16 < )

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGrid>()

		    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGridBuffer>()

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowPathfindingDebugGridSystem/ShowPathfindingDebugGridActive>()
		    ulong local27 = 0

		    ..ctor(componentType4, componentType5, componentType6) //(ComponentType a, ComponentType b, ComponentType c)

		    .RemoveComponent()
		    local16 += 1
		endwhile
        
		local18 += 1
		throw new System.MissingMethodException()

		if (local3 != 0)
            goto INSN_183BBC7D6
        endif

		if (local18 == 0)
            goto INSN_183BBC3CF
        endif
		System.Int32 local31 = local18 - 1

		INSN_183BBC3CF:
		ulong local32 = 0

		System.Boolean isEmptyIgnoreFilter = local31.IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter != False)
            goto INSN_183BBC7A8
        endif
		ulong local34 = 0

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray3 = .ToEntityArray(local32) //(Allocator allocator)
		throw new System.MissingMethodException()

		if (local3 != 0)
            goto INSN_183BBC7E1
        endif

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		ProjectM.ShowPathfindingDebugGrid componentData = .GetComponentData<ProjectM.ShowPathfindingDebugGrid>()

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData2.

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		ProjectM.Pathfinding.LastPathRequest componentData3 = .GetComponentData<ProjectM.Pathfinding.LastPathRequest>()
		System.Boolean destroy = componentData3.PathRequest.Destroy

		if (constant65 == 0)
            goto INSN_183BBC7A8
        endif
		ProjectM.BoundsMinMax searchBounds = componentData3.PathRequest.SearchBounds
		ProjectM.Pathfinding.TerrainData agentTerrainPreferences = componentData3.PathRequest.AgentTerrainPreferences
		ProjectM.Pathfinding.PathfindingSolver solver = componentData3.PathRequest.Solver
		ProjectM.Pathfinding.PathRequestStatus status = componentData3.PathRequest.Status

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		System.Single single = snappedPosition.z

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		Unity.Mathematics.int2 int22 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.DrawGridBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.DrawGridBuffer>()
		  = bufferFromEntity3.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DrawGrid> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.DrawGrid>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Jobs.JobHandle dependency = .Dependency

		if (constant65 != 0)
            goto INSN_183BBC6F0
        endif

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.ShowPathfindingDebugGridSystem/ShowPreviewGridJob>()

		.set_Dependency()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		.Complete()

		INSN_183BBC7A8:
		return

		INSN_183BBC7CB:

		INSN_183BBC7D6:

		INSN_183BBC7E1:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowPathfindingDebugGridSystem
	ProjectM.BoundsMinMax GetGridBounds(Unity.Mathematics.float3 position, System.Single radius)

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		System.Single single = snappedPosition.z

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		Unity.Mathematics.int2 int22 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		this. = int2
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowPathfindingDebugGridSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowPathfindingDebugGridSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


