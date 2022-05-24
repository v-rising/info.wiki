Type: <>c__DisplayClass_UpdateGlobalPatrol


	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.MovePatrolState& movePatrolState, Unity.Entities.DynamicBuffer`1<ProjectM.WaypointTargetBufferEntry>& waypoints, ProjectM.UnitCompositionSpawner& spawnerData, ProjectM.GlobalPatrolState& patrolState, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit>& activeUnits, Unity.Entities.DynamicBuffer`1<ProjectM.PatrolBusStopNode>& busStops)
		ulong local8 = 0
		movePatrolState.Flip = local8
		ProjectM.PatrolStatus status = movePatrolState.Status

		if (status != 6)

		    if (status != 5)

		        System.Int32 length = waypoints.Length

		        if (length != 0)
		            ulong local11 = 0

		            System.Int32 length2 = waypoints.Length

		            if (length2 > 0)

		                T item = waypoints.Item
		                  = .
		                  = .

		                System.Boolean boolean = .HasComponent()

		                if (boolean == False)

		                    System.Boolean boolean2 = .HasComponent()

		                    if (boolean2 == False)

		                        System.Boolean boolean3 = .HasComponent()

		                        if (boolean3 != False)

		                            ProjectM.Behaviours.BehaviourTreeState item2 = .Item

		                            if (item2 != 0xFFFFFEFF)
                                        goto INSN_181BC16DC
                                    endif
		                        endif
                                
		                        local11 += 1

		                        System.Int32 length3 = .Length

		                        if (local11 >= length3)
                                    goto INSN_181BC16ED
                                endif

		                        INSN_181BC16DC:

		                        if (movePatrolState.Status != 0)
                                    goto INSN_181BC175C
                                endif
		                        movePatrolState.Status = 3

		                        INSN_181BC16ED:
		                    endif
                            
		                    ulong local22 = 0

		                    while (movePatrolState.Status == 3)

		                        if (local22 == 0)
		                            movePatrolState.Status = local11
		                        endif
                                

		                        System.Int32 length4 = waypoints.Length

		                        if (length4 <= 0)
                                    goto INSN_181BC177A
                                endif

		                        T item3 = waypoints.Item
		                          = .
		                        movePatrolState. = waypoints

		                        System.Int32 length5 = waypoints.Length

		                        INSN_181BC175C:
		                    endwhile
                            
		                    goto INSN_181BC16FE
                            

		                    T item4 = waypoints.Item
		                      = .
		                    movePatrolState.ToPosition.z = waypoints

		                    INSN_181BC177A:
		                    System.Single waypointProgress = movePatrolState.WaypointProgress
		                    ulong local31 = 0
		                    movePatrolState.WaypointProgress = local31

		                    System.Int32 length6 = waypoints.Length

		                    if (length6 <= 0)
                                goto INSN_181BC17B5
                            endif
		                    ulong local33 = 0

		                    waypoints.RemoveAt(local33) //(Int32 index)

		                    INSN_181BC17B5:

		                    System.Int32 length7 = waypoints.Length
		                    movePatrolState.WaypointProgress = 1

		                    T value = .Value
		                      = .

		                    ProjectM.Terrain.WorldRoadGraph item5 = .Item

		                    System.Boolean boolean4 = ProjectM.Terrain.WorldRoadGraph.TryGetBusStop()

		                    if (boolean4 == False)
                                goto INSN_181BC18DF
                            endif
		                    ulong local40 = 0

		                    if ( <= local40)
                                goto INSN_181BC18DF
                            endif
		                    ulong local41 = 0
		                    movePatrolState.WaitTime = local31
		                    movePatrolState.WaitDuration = 

		                    ..ctor(local40) //(T value)
		                    movePatrolState.WaitRotation = local40
		                    movePatrolState. = local41

		                    INSN_181BC18DF:

		                    ProjectM.PatrolMoveSystem.CreateNextPathRequest()

		                    this.SetComponent<ProjectM.GlobalPatrolState>()
		                    movePatrolState.Status = 6
		                else
		                    ulong local45 = 0

		                    ProjectM.PatrolMoveSystem.CreateNextPathRequest()

		                    this.SetComponent<ProjectM.GlobalPatrolState>()
		                    . = 1
		                else

		                    System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		                    if (boolean5 != False)

		                        ProjectM.Terrain.RoadPathfindingRequest item6 = .Item
		                          = item6.
		                        ProjectM.AssetGuid busStopGuid = item6.End.BusStopGuid
		                        ProjectM.Terrain.RoadPathRequestStatus status2 = item6.Status
		                          = item6.
		                        ProjectM.AssetGuid busStopGuid2 = item6.End.BusStopGuid

		                        if (item6.Status != 0)

		                            if (item6.Status == 1)
		                                System.Object[] local55 = new System.Object[6]
		                                local55[0] = local55
		                                local55[1] = entity
		                                local55[2] = entity
		                                local55[3] = entity
		                                local55[4] = entity
		                                local55[5] = entity

		                                System.String string = System.String.Format("PathFinding request Failed! Patrol: {0},{1} FromChunk: [{2},{3}] ToChunk:[{4},{5}]", local55) //(String format, Object[] args)
		                                ulong local58 = 0

		                                UnityEngine.Debug.LogError(string) //(Object message)

		                                this.DestroyEntity(local58) //(Entity e)
		                                ulong local60 = 0

		                                [instruction error - managed method being called is null]

		                                this.SetComponent<ProjectM.GlobalPatrolState>()
		                            else
		                                ulong local61 = 0
		                                movePatrolState.WaypointProgress = local61

		                                Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		                                waypoints.Clear()

		                                System.Int32 length8 = waypoints.Length

		                                if (length8 > 0)

		                                    while (local61 > 0)
		                                        System.Int32 -1 = 4294967295

		                                        T item8 = waypoints.Item
		                                          = .

		                                        T item9 = waypoints.Item
		                                          = .

		                                        while (local61 == 0)

		                                            while (local61 == 0)

		                                                while (local61 != 0)

		                                                    T item10 = .Item
		                                                      = .

		                                                    System.Int32 int32 = waypoints.Add()
		                                                    local61 += 1

		                                                    System.Int32 length9 = waypoints.Length
		                                                endwhile
                                                        
		                                                goto INSN_181BC1D58
                                                        

		                                                this.DestroyEntity()
		                                                ulong local70 = 0

		                                                [instruction error - managed method being called is null]

		                                                this.SetComponent<ProjectM.GlobalPatrolState>()
		                                                System.Boolean local72 =  != local61
		                                                movePatrolState.Status = local72
		                                            else

		                                                UnityEngine.Debug.LogError("PathFinding request entity is missing! REDO, SOMETHING WENT WRONG!") //(Object message)
		                                            endif
                                                    
		                                            movePatrolState.Status = 5
		                                        endif
                                                
		                                        return
		                                        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol
	System.Void ReadFromDisplayClass(ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		Unity.Mathematics.Random random = displayClass.random
		  = displayClass.
		this.random = random
		this.commandBuffer = commandBuffer
		System.Nullable`1<ProjectM.Terrain.WorldRoadGraph> worldRoadGraph = displayClass.worldRoadGraph
		this.worldRoadGraph = worldRoadGraph
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol
	System.Void WriteToDisplayClass(ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)
		Unity.Mathematics.Random random = this.random
		  = this.
		displayClass.random = random
		displayClass.commandBuffer = constant1
		System.Nullable`1<ProjectM.Terrain.WorldRoadGraph> worldRoadGraph = this.worldRoadGraph
		displayClass.worldRoadGraph = worldRoadGraph
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 104 = 104
		firstEntityIndex = chunkIndex

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.WaypointTargetBufferEntry> runtime_waypoints = runtimes.runtime_waypoints
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.GlobalPatrolState> runtime_patrolState = runtimes.runtime_patrolState
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.PatrolBusStopNode> runtime_busStops = runtimes.runtime_busStops
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    ProjectM.MovePatrolState movePatrolState = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.UnitCompositionSpawner unitCompositionSpawner = .For(local6) //(Int32 i)

		    ProjectM.GlobalPatrolState globalPatrolState = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer3 = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol
	System.Void ScheduleTimeInitialize(ProjectM.PatrolMoveSystem componentSystem, ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PatrolMoveSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.RoadPathfindingRequest> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Terrain.RoadPathfindingRequest>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_RoadPathfindingRequest_0 = constant15
		this._ComponentDataFromEntity_RoadPathfindingRequest_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.RoadPathfindingResult> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.RoadPathfindingResult>()
		  = bufferFromEntity.
		this._BufferFromEntity_RoadPathfindingResult_1 = constant19
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Dead_2 = constant23
		this._ComponentDataFromEntity_Dead_2.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Disabled> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Entities.Disabled>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Disabled_3 = constant27
		this._ComponentDataFromEntity_Disabled_3.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTreeState> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Behaviours.BehaviourTreeState>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_BehaviourTreeState_4 = constant29
		this._ComponentDataFromEntity_BehaviourTreeState_4.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol/ProjectM.RunWithoutJobSystem_00000B12$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol <>c__DisplayClass_UpdateGlobalPatrol = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol>()
		return


