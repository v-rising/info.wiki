Type: PathfindingUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static Unity.Mathematics.float2 WorldToPathfinding(Unity.Mathematics.float2 pos, System.Single worldSpaceRadius)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static Unity.Mathematics.float2 WorldToPathfinding(System.Single x, System.Single y, System.Single worldSpaceRadius)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static Unity.Mathematics.float2 PathfindingToWorld(Unity.Mathematics.float2 pos, System.Single worldSpaceRadius)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static Unity.Mathematics.float2 PathfindingToWorld(System.Single x, System.Single y, System.Single worldSpaceRadius)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static Unity.Mathematics.int2 WorldToPathfindingTile(Unity.Mathematics.float2 pos, System.Single worldSpaceRadius)

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile(pos) //(float2 pos)
		return int2



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static System.Boolean TryFindValidTile(Unity.Mathematics.float2 pos, System.Single worldSpaceRadius, ProjectM.Pathfinding.TerrainData& agentTerrainData, ProjectM.Terrain.TerrainChunkLookup terrainChunks, ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly& pathfindingTerrainDataBuffers, Unity.Mathematics.int2& result)
		. = 0
		. = 0

		System.Boolean boolean = ProjectM.Pathfinding.PathfindingUtility.TryFindFirstWalkable()

		if (boolean == False)

		    System.Boolean boolean2 = ProjectM.Pathfinding.PathfindingUtility.TryFindFirstWalkable()

		    if (boolean2 == False)
		    else

		        Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile(pos) //(float2 pos)
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static Unity.Mathematics.int2 WorldToPathfindingTile(System.Single x, System.Single y, System.Single worldSpaceRadius)

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile(null) //(float2 pos)
		return int2



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static Unity.Mathematics.float2 PathfindingTileToWorld(Unity.Mathematics.int2 tile, System.Single worldSpaceRadius)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld(tile) //(int2 tile)
		return float2



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static Unity.Mathematics.float2 PathfindingTileToWorld(System.Int32 x, System.Int32 y, System.Single worldSpaceRadius)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()
		return float2



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static System.Void SetImpassableWithinBounds(Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> terrainData, Unity.Mathematics.int2 arraySize, ProjectM.BoundsMinMax bounds, System.Int32 impassableCount, System.Boolean addInsteadOfSet)
		ulong local5 = 0

		if (impassableCount > 0)

		    terrainData.Increment()

		    if (impassableCount == 0)
		    endif
            

		    if ( >= local5)
                goto INSN_1852D0749
            endif
		    System.Int32 local8 = arraySize.x
		    System.Void* local9 = terrainData.m_Buffer

		    if (terrainData >= local5)
                goto INSN_1852D0663
            endif
		    local9 += 1
		    System.Void* local10 = terrainData.m_Buffer
		    local10. = 
		    local10. = 

		    INSN_1852D0663:
		     += 1
		    local8 += arraySize

		    if ( >= local5)
                goto INSN_1852D0741
            endif
		    System.Int32 local11 = arraySize.x

		    if ( >= local8)
                goto INSN_1852D072A
            endif
		     += local5
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    ProjectM.Pathfinding.TerrainData terrainData = ProjectM.Pathfinding.TerrainData.op_Addition()
		     += 1

		    INSN_1852D072A:
		     += 1
		    local11 += arraySize

		    INSN_1852D0741:

		    INSN_1852D0749:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static ProjectM.Pathfinding.PathfindingAgentSize GetAgentSize(System.Single mapCollisionRadius)

		System.Single single = ProjectM.Tiles.SpaceConversion.LocalToTileUnsnapped(mapCollisionRadius) //(Single value)

		UnityEngine.Debug.LogError("Pathfinding Agent has a larger MapCollision radius than we support. Radius must be less than 2 tiles.") //(Object message)
		return 2
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static System.Boolean LineOfSight(Unity.Mathematics.float3 startWorldPos, Unity.Mathematics.float3 endWorldPos, System.Single mapCollisionRadius, ProjectM.Pathfinding.TerrainData& agentTerraninData, ProjectM.Terrain.TerrainChunkLookup terrainChunks, ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly& pathfindingTerrainDataBuffers)
		ulong local6 = 0
		System.Int32 104 = 104
		System.Int32 104 = 104
		System.Single single = endWorldPos.z

		..ctor(0.5, 0x3200, 0x3200) //(Single cellSize, Int32 gridSizeX, Int32 gridSizeY)

		ProjectM.Pathfinding.PathfindingAgentSize agentSize = ProjectM.Pathfinding.PathfindingUtility.GetAgentSize(mapCollisionRadius) //(Single mapCollisionRadius)
		  = startWorldPos.

		..ctor()
		  = startWorldPos.
		  = startWorldPos.

		..ctor()

		.InitializeTraversal()

		if (agentSize == constant25)
		    ulong local18 = 0

		    Unity.Mathematics.int2 xY = .XY

		    T t = .Step(local18) //(int2 worldTile)
		else

		    if (agentSize == constant28)
		        ulong local21 = 0

		        Unity.Mathematics.int2 xY2 = .XY

		        T t2 = .Step(local21) //(int2 worldTile)
		    endif
            
		      = .
		endif
        

		System.Byte byte = .Get(3) //(TerrainType terrainType)

		if (byte != constant33)
            goto INSN_1852D0438
        endif
		System.Byte byte2 = agentTerraninData._B4

		System.Single single2 = ProjectM.Pathfinding.TerrainData.Reduce()

		if (byte == constant33)
            goto INSN_1852D041C
        endif

		if (byte != constant33)
            goto INSN_1852D0438
        endif

		INSN_1852D041C:

		System.Boolean boolean = .UpdateTraversal()

		if (boolean == False)

		    INSN_1852D0438:
		    ulong local32 = 0
		    return local32



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static System.Boolean TryFindFirstWalkable(Unity.Mathematics.float2 startWorldPos, Unity.Mathematics.float2 endWorldPos, System.Single mapCollisionRadius, ProjectM.Pathfinding.TerrainData& agentTerrainData, ProjectM.Terrain.TerrainChunkLookup terrainChunks, ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly& pathfindingTerrainDataBuffers, Unity.Mathematics.float2& result)
		ulong local7 = 0
		System.Int32 104 = 104
		System.Int32 104 = 104

		..ctor(0.5, 0x3200, 0x3200) //(Single cellSize, Int32 gridSizeX, Int32 gridSizeY)

		ProjectM.Pathfinding.PathfindingAgentSize agentSize = ProjectM.Pathfinding.PathfindingUtility.GetAgentSize(mapCollisionRadius) //(Single mapCollisionRadius)

		..ctor()

		..ctor()

		.InitializeTraversal()
		ulong local16 = 0

		if (agentSize == constant22)
		    ulong local17 = 0

		    Unity.Mathematics.int2 xY = .XY

		    T t = .Step(local17) //(int2 worldTile)
		else

		    if (agentSize == constant25)
		        ulong local20 = 0

		        Unity.Mathematics.int2 xY2 = .XY

		        T t2 = .Step(local20) //(int2 worldTile)
		    endif
            
		      = .
		endif
        

		System.Byte byte = .Get(3) //(TerrainType terrainType)

		if (byte != constant32)
            goto INSN_1852D0ABB
        endif
		System.Byte byte2 = agentTerrainData._B4

		System.Single single = ProjectM.Pathfinding.TerrainData.Reduce()

		System.Boolean isPositiveInfinity = System.Single.IsPositiveInfinity(single) //(Single f)

		if (isPositiveInfinity != False)
            goto INSN_1852D0ABB
        endif

		Unity.Mathematics.int2 xY3 = .XY

		System.Boolean boolean = .UpdateTraversal()

		if (boolean == False)

		    INSN_1852D0ABB:

		    if (1 != 0)
                goto INSN_1852D0AD0
            endif
		    ulong local36 = 0
		    boolean.m_value = local36

		    INSN_1852D0AD0:

		    Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld(xY3) //(int2 tile)
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingUtility
	static System.Void CopyPath(Unity.Entities.Entity from, Unity.Entities.Entity to, System.Boolean aiDebugEnabled, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pathfinding.PathRequest> getPathRequest, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pathfinding.LastPathRequest> getLastPathRequest, Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathBuffer> getPathBuffer, Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.UnsmoothedPathBuffer> getUnsmoothedPathBuffer, Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer> getPathRequestFilledSegments, Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer> getPathRequestSolveDebug)
		ulong local9 = 0

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		.CopyFrom()

		T item3 = .Item
		  = .
		  = .
		  = .
		  = .

		.set_Item(to, from) //(Entity entity, T value)

		Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		.CopyFrom()

		if (aiDebugEnabled != False)

		    System.Boolean boolean = .HasComponent(from) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent(to) //(Entity entity)

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		            Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		            .CopyFrom()
		        endif
                

		        System.Boolean boolean3 = .HasComponent(from) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_1852D006A
                endif

		        System.Boolean boolean4 = .HasComponent(to) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_1852D006A
                endif

		        Unity.Entities.DynamicBuffer`1<T> item8 = .Item

		        Unity.Entities.DynamicBuffer`1<T> item9 = .Item

		        .CopyFrom()
		    endif
            
		    return


