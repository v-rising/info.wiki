Type: BehaviourTreeUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static System.Boolean LineOfSight(Unity.Mathematics.float3 start, Unity.Mathematics.float3 end, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		  = jobData.
		System.Single single = end.z
		System.Single single2 = start.z

		System.Boolean boolean = ProjectM.LineOfSightUtility.AiLineOfSight()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static System.Boolean PathfindingLineOfSight(Unity.Mathematics.float3 start, Unity.Mathematics.float3 end, System.Single mapCollisionRadius, ProjectM.Pathfinding.TerrainData& agentTerrainData, ProjectM.MiscAiGameplayData& miscAiGameplayData, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		if ( == 0)
		    System.Single single = end.z
		    System.Single single2 = start.z

		    System.Boolean boolean = ProjectM.Pathfinding.PathfindingUtility.LineOfSight()
		    return boolean
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static System.Boolean TryFindFirstWalkable(Unity.Mathematics.float2 start, Unity.Mathematics.float2 end, System.Single mapCollisionRadius, ProjectM.Pathfinding.TerrainData& agentTerrainData, ProjectM.Behaviours.BehaviourTreeJobData& jobData, Unity.Mathematics.float2& result)

		System.Boolean boolean = ProjectM.Pathfinding.PathfindingUtility.TryFindFirstWalkable()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static System.Boolean TryGetIndexOf(ProjectM.Behaviours.BehaviourTreeNode& node, System.UInt16 childNodeIndex, System.Int32& result)
		ulong local3 = 0

		if ( > local3)

		    System.UInt16 item = .Item

		    if (constant7 == childNodeIndex)
                goto INSN_182833B35
            endif
		    local3 += 1
		endif
        
		ulong local5 = 0
		return local5

		INSN_182833B35:



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static Unity.Entities.Entity CreatePathRequest(Unity.Entities.Entity owner, ProjectM.Pathfinding.PathfindingSolver solver, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, System.Int32 maxExpansionsOverride)

		T item = .Item
		  = .

		T item2 = .Item
		  = .

		T item3 = .Item

		if (constant13 == 0xFFFFFFFFFFFFFFFF)
		endif
        

		ProjectM.Pathfinding.PathRequest pathRequest = ProjectM.Pathfinding.PathRequest.Create()
		EntityCommandBufferSafe/ParallelWriter postUpdateBarrier = jobData.PostUpdateBarrier
		  = pathRequest.

		Unity.Entities.Entity entity = .CreateEntity()

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .AddBuffer()

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static Unity.Entities.Entity CreatePathRequestEntity(EntityCommandBufferSafe/ParallelWriter commandBuffer, System.Int32 jobIndex, ProjectM.Pathfinding.PathRequest& pathRequest)

		Unity.Entities.Entity entity = commandBuffer.CreateEntity(jobIndex) //(Int32 sortKey)
		  = pathRequest.
		System.Byte byte = pathRequest.AgentTerrainPreferences._B4
		ProjectM.Pathfinding.ApproachPathfindingSolver approachSolver = pathRequest.Solver.ApproachSolver
		Unity.Entities.Entity agentEntity = pathRequest.AgentEntity

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .AddBuffer()

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static ProjectM.Behaviours.BehaviourTreeResult FindPathToPosition_Initialize(Unity.Mathematics.float2 pos, System.Int32 requestEntityBlackboardIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, System.Int32 maxExpansionsOverride)
		ulong local6 = 0
		ulong local7 = 0

		T item = .Item
		  = .

		T item2 = .Item
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = jobData.TerrainChunks

		System.Boolean boolean = ProjectM.Pathfinding.PathfindingUtility.TryFindValidTile()

		if (boolean != False)

		    ProjectM.Pathfinding.PathfindingSolver pathfindingSolver = ProjectM.Pathfinding.PathfindingSolver.Approach()
		    Unity.Entities.Entity subject = context.Subject

		    Unity.Entities.Entity entity = ProjectM.Behaviours.BehaviourTreeUtility.CreatePathRequest()
		    Unity.Entities.Entity subject2 = context.Subject

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		else
		endif
        
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static ProjectM.Behaviours.BehaviourTreeUtility/FindPathToPositionTickResult FindPathToPosition_Tick(System.Int32 pathRequestRegisterIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(pathRequestRegisterIndex) //(Int32 registerIndex)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    if (item != 0)

		        if (item != 1)
		            return item
		        endif
                

		        .set_Item()
		        ulong local9 = 0

		        [instruction error - managed method being called is null]

		        context.WriteToBlackboard<Unity.Entities.Entity>()
		    endif
            
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static System.Void FindPathToPosition_Abort(System.Int32 pathRequestRegisterIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(pathRequestRegisterIndex) //(Int32 registerIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]

		context.WriteToBlackboard<Unity.Entities.Entity>(pathRequestRegisterIndex, entity) //(Int32 registerIndex, T value)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    .set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static System.Boolean TryGetRandomTileInArea(Unity.Mathematics.float2 pos, Unity.Mathematics.float2 radius, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, Unity.Mathematics.float2& result, System.Int32 maxTries)
		ulong local7 = 0

		T item = .Item
		  = .

		ProjectM.Pathfinding.PathfindingAgentSize agentSize = ProjectM.Pathfinding.PathfindingUtility.GetAgentSize()

		if ( > 0)

		    Unity.Mathematics.Random random = jobData.GetRandom()
		    System.UInt32 local14 = random.state
		    System.UInt32 local15 = random.state

		    jobData.SetRandom()

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		    System.Boolean boolean = .TryGetCoreChunk(terrainChunk, local7) //(TerrainChunk coordinate, Entity& terrainChunkEntity)

		    if (boolean != False)

		        Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> bufferFromEntity = .GetBufferFromEntity()

		        Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		        System.Single single = float3.z

		        Unity.Mathematics.int2 relativeTileCoordinate = .GetRelativeTileCoordinate()

		        System.Int32 tileIndex = ProjectM.Terrain.TerrainUtility.GetTileIndex(relativeTileCoordinate) //(int2 xy)

		        System.Byte byte = relativeTileCoordinate.Get(3) //(TerrainType terrainType)

		        if (byte == constant41)
                    goto INSN_182833F18
                endif
		    endif
            
		    local7 += 1
		endif
        
		ulong local36 = 0
		agentSize.value__ = local36
		ulong local37 = 0
		return local37

		INSN_182833F18:



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static System.Void SetMoveSpeed(ProjectM.Behaviours.BehaviourTreeJobData& jobData, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, System.Single moveSpeed)
		System.Int32 120 = 120

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		T item2 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		.Set()

		.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static System.Boolean IsBlocked(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, Unity.Mathematics.float2& subjectPosition, Unity.Mathematics.float2& direction)

		T item = .Item

		T item2 = .Item
		Unity.Entities.Entity subject = context.Subject

		ProjectM.MiscAiGameplayData item3 = .Item

		ProjectM.MiscAiGameplayData item4 = .Item
		  = item4.

		ProjectM.MiscAiGameplayData item5 = .Item

		if (constant19 == 0)
		      = item5.
		    ProjectM.Terrain.TerrainChunkLookup terrainChunks = jobData.TerrainChunks

		    System.Boolean boolean = ProjectM.Pathfinding.PathfindingUtility.LineOfSight()
		else
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static ProjectM.Behaviours.BehaviourTreeResult ParseBool(System.Boolean value)
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static System.Void Serialize(T value, System.Void* ptr)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static System.Byte[] Serialize(T value)
		System.Byte[] local1 = new System.Byte[0]
		return local1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeUtility
	static T Deserialize(System.Void* ptr)

		[instruction error - managed method being called is null]
		return 


