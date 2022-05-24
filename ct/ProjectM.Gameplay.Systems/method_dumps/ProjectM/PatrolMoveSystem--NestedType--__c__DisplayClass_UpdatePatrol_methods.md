Type: <>c__DisplayClass_UpdatePatrol


	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdatePatrol
	System.Void OriginalLambdaBody(ProjectM.MovePatrolState& movePatrolState, ProjectM.PatrolState& patrolState, ProjectM.UnitCompositionSpawner& spawner, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.Velocity& velocity, Unity.Entities.DynamicBuffer`1<ProjectM.FormationOffsetBuffer>& offsets, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit>& activeUnits)
		ulong local9 = 0
		movePatrolState.Flip = local9
		ProjectM.PatrolStatus status = movePatrolState.Status

		if (status == 4)

		    if (spawner.ForceDespawn == False)
		        movePatrolState.Status = 5
		    endif
            

		    if (status == 5)
                goto INSN_181BC31AF
            endif

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_181BC33F6
            endif
		    Unity.Entities.Entity toWaypoint = patrolState.ToWaypoint

		    System.Boolean boolean2 = .HasComponent(toWaypoint) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_181BC33F6
            endif

		    T item = .Item
		      = .

		    T item2 = .Item
		    ulong local18 = 0
		      = .

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_181BC304E
            endif

		    T item3 = .Item
		      = .
		      = .

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 != False)
                goto INSN_181BC3021
            endif

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_181BC301D
            endif

		    ProjectM.Behaviours.BehaviourTreeState item4 = .Item

		    if (item4 != 0xFFFFFEFF)
                goto INSN_181BC30F8
            endif

		    INSN_181BC301D:

		    INSN_181BC3021:
		    local18 += 1

		    System.Int32 length2 = .Length
		    ulong local28 = 0

		    INSN_181BC304E:

		    while (movePatrolState.Status == 3)

		        if (local28 == 0)
		            movePatrolState.Status = local18
		        endif
                
		        System.Single waypointProgress = movePatrolState.WaypointProgress
		        movePatrolState. = length2
		        movePatrolState.ToPosition.z = length2
		        Unity.Entities.BufferFromEntity`1<ProjectM.PathWaypointNeighbours> getNeighbours = this.getNeighbours
		          = this.

		        Unity.Entities.Entity nextWaypoint = ProjectM.PatrolMoveSystem.GetNextWaypoint()

		        if (nextWaypoint == 0)
                    goto INSN_181BC3111
                endif

		        if (movePatrolState.Type != 2)
                    goto INSN_181BC3111
                endif
		        movePatrolState.WaypointProgress = 1
		        movePatrolState.Status = 4
		        nextWaypoint. = 1

		        INSN_181BC30F8:

		        if (movePatrolState.Status == local18)
		        endwhile
                
		        goto INSN_181BC305D
                
		        movePatrolState.Status = 3

		        INSN_181BC3111:
		        movePatrolState.WaypointProgress = local18

		        if (nextWaypoint == 0)
                    goto INSN_181BC312B
                endif
		        movePatrolState.WaitDuration = 0.1
		        movePatrolState.WaitTime = local18
		        movePatrolState.Status = 2

		        INSN_181BC312B:
		        Unity.Entities.Entity toWaypoint2 = patrolState.ToWaypoint

		        System.Boolean boolean5 = .HasComponent(toWaypoint2) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_181BC319C
                endif
		        movePatrolState.WaitTime = local18

		        T item5 = .Item
		        movePatrolState.WaitDuration = constant60
		        movePatrolState.WaitRotation = 0
		        movePatrolState. = 0
		        movePatrolState.Status = 1

		        INSN_181BC319C:
		        Unity.Entities.Entity toWaypoint3 = patrolState.ToWaypoint
		        patrolState.FromWaypoint = toWaypoint3
		        patrolState.ToWaypoint = nextWaypoint

		        INSN_181BC31AF:

		        T item6 = .Item
		        ulong local40 = 0
		          = .
		        Unity.Entities.BufferFromEntity`1<ProjectM.PathWaypointNeighbours> getNeighbours2 = this.getNeighbours
		          = this.
		        patrolState.FromWaypoint = 0

		        Unity.Entities.Entity nextWaypoint2 = ProjectM.PatrolMoveSystem.GetNextWaypoint()
		        patrolState.ToWaypoint = nextWaypoint2

		        System.Boolean boolean6 = nextWaypoint.HasComponent()

		        if (boolean6 == False)
                    goto INSN_181BC33F6
                endif
		        Unity.Entities.Entity toWaypoint4 = patrolState.ToWaypoint

		        System.Boolean boolean7 = nextWaypoint.HasComponent(toWaypoint4) //(Entity entity)

		        if (boolean7 == False)
                    goto INSN_181BC33F6
                endif

		        T item7 = .Item
		          = .

		        T item8 = .Item
		          = .

		        Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		        System.Single single = float3.z

		        Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		        quaternion.value = constant89
		        quaternion. = this
		        movePatrolState. = this
		        movePatrolState.ToPosition.z = nextWaypoint

		        if (movePatrolState.Type != 2)
                    goto INSN_181BC33F2
                endif

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_181BC33F6
                endif

		        INSN_181BC33F2:
		        movePatrolState.Status = local40

		        INSN_181BC33F6:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdatePatrol
	System.Void ReadFromDisplayClass(ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.PathWaypointNeighbours> getNeighbours = displayClass.getNeighbours
		Unity.Mathematics.Random random = displayClass.random
		  = displayClass.
		this.random = random
		this.getNeighbours = getNeighbours
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdatePatrol
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 96 = 96
		firstEntityIndex = chunkIndex

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdatePatrol/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.UnitCompositionSpawner> runtime_spawner = runtimes.runtime_spawner
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.FormationOffsetBuffer> runtime_offsets = runtimes.runtime_offsets
		  = runtimes.
		  = runtimes.
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdatePatrol
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdatePatrol/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.MovePatrolState movePatrolState = runtimes.For(local5) //(Int32 i)

		    ProjectM.PatrolState patrolState = .For(local5) //(Int32 i)

		    ProjectM.UnitCompositionSpawner unitCompositionSpawner = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.Velocity velocity = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdatePatrol
	System.Void ScheduleTimeInitialize(ProjectM.PatrolMoveSystem componentSystem, ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PatrolMoveSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PathSettings> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PathSettings>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PathSettings_0 = constant16
		this._ComponentDataFromEntity_PathSettings_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PathWaypointNode> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PathWaypointNode>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_PathWaypointNode_1 = constant20
		this._ComponentDataFromEntity_PathWaypointNode_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Dead_2 = constant24
		this._ComponentDataFromEntity_Dead_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTreeState> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Behaviours.BehaviourTreeState>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_BehaviourTreeState_3 = constant28
		this._ComponentDataFromEntity_BehaviourTreeState_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PathWaypointNodeWait> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.PathWaypointNodeWait>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_PathWaypointNodeWait_4 = constant30
		this._ComponentDataFromEntity_PathWaypointNodeWait_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()


