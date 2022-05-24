Type: LineOfSightUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.LineOfSightUtility
	static System.Boolean LineOfSight(Unity.Mathematics.float3 startWorldPos, Unity.Mathematics.float3 endWorldPos, System.Single eyeHeight, ProjectM.Terrain.TerrainChunkLookup terrainChunks, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> chunkLineOfSightFromEntity, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> chunkGameplayHeightsFromEntity)
		System.Int32 104 = 104
		ulong local7 = 0
		System.Int32 104 = 104
		ulong local8 = 0
		System.Single single = startWorldPos.z
		System.Single single2 = endWorldPos.z
		ulong local11 = 0
		ulong local12 = 0

		..ctor()

		..ctor()

		.InitializeTraversal(local12, eyeHeight, single, single2) //(Single x1, Single x2, Single y1, Single y2)

		ProjectM.Terrain.ChunkLineOfSight chunkLineOfSight = .Step(local7) //(int2 worldTile)

		ProjectM.Terrain.ChunkGameplayHeights chunkGameplayHeights = .Step(local7) //(int2 worldTile)

		[instruction error - managed method being called is null]

		if (chunkLineOfSight <= 2)

		    if (chunkLineOfSight > 1)
		    endif
            

		    if (constant18 > )
                goto INSN_182582433
            endif

		    System.Boolean boolean = .UpdateTraversal()

		    if (boolean == False)
		    else
		        ulong local23 = 0
		    endif
            
		    return local23



	Generated Pseudocode:

	Declaring Type: ProjectM.LineOfSightUtility
	static System.Boolean AiLineOfSight(Unity.Mathematics.float3 startWorldPos, Unity.Mathematics.float3 endWorldPos, ProjectM.Terrain.TerrainChunkLookup terrainChunks, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> chunkLineOfSightFromEntity)
		ulong local4 = 0
		System.Int32 104 = 104
		System.Single single = startWorldPos.z
		System.Single single2 = endWorldPos.z
		ulong local7 = 0
		ulong local9 = 0
		  = chunkLineOfSightFromEntity.

		..ctor()

		.InitializeTraversal()

		ProjectM.Terrain.ChunkLineOfSight chunkLineOfSight = .Step(local4) //(int2 worldTile)

		if (chunkLineOfSight <= 4)

		    System.Boolean boolean = .UpdateTraversal()

		    if (boolean == False)
		    else
		        ulong local17 = 0
		    endif
            
		    return local17


