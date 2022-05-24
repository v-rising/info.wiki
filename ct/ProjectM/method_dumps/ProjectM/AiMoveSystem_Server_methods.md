Type: AiMoveSystem_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Velocity>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiMove_Shared>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityInput>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ControlledBy>()
		local9[0] = componentType5
		entityQueryDesc.None = local9

		if (componentType5 != 0)
		    local1[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this._AiMoveQuery = constant42

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		    this._ServerDebugSettingsAccessor = constant45

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		    this._ServerTimeAccessor = constant48

		    Unity.Entities.World world = base.World

		    ProjectM.CurveCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		    this._CurveCollectionSystem = orCreateSystem
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	System.Void OnUpdate()
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettingsAccessor = this._ServerDebugSettingsAccessor
		ulong local2 = 0

		System.Boolean isNpcsEnabled = ProjectM.AiUtility.IsNpcsEnabled(_ServerDebugSettingsAccessor) //(SingletonAccessor`1 serverDebugSettings)

		this.SchedulePreMoveJobs(isNpcsEnabled) //(Boolean isNpcsEnabled)

		Unity.Core.TimeData time = base.Time

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = base.GetComponentDataFromEntity<Unity.Transforms.Translation>()

		if (isNpcsEnabled != False)

		    Unity.Core.TimeData time2 = base.Time

		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Velocity> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Velocity>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Dead> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.Dead>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.MapCollision> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.MapCollision>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.AiMove_Shared> componentTypeHandle5 = .GetComponentTypeHandle<ProjectM.AiMove_Shared>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.AiMove_Server> componentTypeHandle6 = .GetComponentTypeHandle<ProjectM.AiMove_Server>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityInput> componentTypeHandle7 = .GetComponentTypeHandle<ProjectM.EntityInput>()
		    ProjectM.CurveCollectionSystem _CurveCollectionSystem = this._CurveCollectionSystem

		    [instruction error - managed method being called is null]
		    Unity.Entities.EntityQuery _AiMoveQuery = this._AiMoveQuery

		    Unity.Jobs.JobHandle dependency = .Dependency
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AiMoveSystem_Server/AiMoveJob>()

		    base.set_Dependency()
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Jobs.JobHandle dependency2 = base.Dependency
		ulong local38 = 0

		.ScheduleTimeInitialize(this) //(AiMoveSystem_Server componentSystem)
		Unity.Entities.EntityQuery <>AiMove_RotateTowardsMouse_entityQuery = this.<>AiMove_RotateTowardsMouse_entityQuery

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_AiMove_RotateTowardsMouse>()

		base.set_Dependency()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	System.Void SchedulePreMoveJobs(System.Boolean isNpcsEnabled)
		ulong local2 = 0
		System.Int32 80 = 80
		System.Int32 88 = 88
		System.Int32 104 = 104
		System.Int32 88 = 88

		Unity.Core.TimeData time = base.Time
		SingletonAccessor`1<ProjectM.ServerTime> _ServerTimeAccessor = this._ServerTimeAccessor

		System.Double serverTime = ProjectM.AiUtility.GetServerTime(_ServerTimeAccessor) //(SingletonAccessor`1 accessor)
		ulong local15 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = local15.GetComponentDataFromEntity<Unity.Transforms.Translation>()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Jobs.JobHandle dependency = .Dependency
		ulong local24 = 0

		.ScheduleTimeInitialize(this) //(AiMoveSystem_Server componentSystem)
		Unity.Entities.EntityQuery <>WriteInterpolationData_entityQuery = this.<>WriteInterpolationData_entityQuery

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_WriteInterpolationData>()

		base.set_Dependency()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		Unity.Jobs.JobHandle dependency2 = base.Dependency
		System.Int32 80 = 80

		this.ScheduleTimeInitialize()
		Unity.Entities.EntityQuery <>ServerPopPathBufferJob_entityQuery = this.<>ServerPopPathBufferJob_entityQuery

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerPopPathBufferJob>()

		base.set_Dependency()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities3 = base.Entities

		Unity.Jobs.JobHandle dependency3 = base.Dependency
		System.Int32 88 = 88

		this.ScheduleTimeInitialize(this) //(AiMoveSystem_Server componentSystem)
		Unity.Entities.EntityQuery <>ServerCopyPathBufferToAiMoveJob_entityQuery = this.<>ServerCopyPathBufferToAiMoveJob_entityQuery

		Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerCopyPathBufferToAiMoveJob>()

		base.set_Dependency()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities4 = base.Entities

		Unity.Jobs.JobHandle dependency4 = base.Dependency
		System.Int32 104 = 104

		this.ScheduleTimeInitialize()
		Unity.Entities.EntityQuery <>UpdateCircleDirAndDistanceOnCast_entityQuery = this.<>UpdateCircleDirAndDistanceOnCast_entityQuery

		Unity.Jobs.JobHandle jobHandle4 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateCircleDirAndDistanceOnCast>()

		base.set_Dependency()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities5 = base.Entities

		Unity.Jobs.JobHandle dependency5 = base.Dependency
		System.Int32 88 = 88

		this.ScheduleTimeInitialize()
		Unity.Entities.EntityQuery <>UpdateSeekDistance_entityQuery = this.<>UpdateSeekDistance_entityQuery

		Unity.Jobs.JobHandle jobHandle5 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateSeekDistance>()

		base.set_Dependency()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	static System.Void ServerPopPathBufferJob(System.Single deltaTime, Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> pathBuffer, Unity.Transforms.Translation& translation, ProjectM.MapCollision& mapCollision, ProjectM.Velocity& velocity)

		System.Int32 length = pathBuffer.Length

		if (length != 0)

		    System.Int32 length2 = pathBuffer.Length
		    System.Int32 local7 = length2 - 1

		    ProjectM.Pathfinding.PathBuffer item = pathBuffer.Item

		    Unity.Mathematics.float2 float2 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld()
		      = translation.

		    System.Single single = Unity.Mathematics.math.distance()
		      = float2 * .
		    ulong local14 = 0
		    System.Int32 local15 = length2 - 1

		    pathBuffer.RemoveAt(local15) //(Int32 index)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	static System.Void ServerCopyPathBufferToAiMoveJob(Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> pathBuffer, ProjectM.AiMove_Shared& aiMoveShared, ProjectM.AiMove_Server& aiMoveServer, ProjectM.MapCollision& mapCollision, Unity.Transforms.Translation& translation)

		if (aiMoveServer.TargettingMode == constant5)

		    System.Int32 length = pathBuffer.Length

		    if (length != 0)

		        System.Int32 length2 = pathBuffer.Length
		        System.Int32 local7 = length2 - 1

		        ProjectM.Pathfinding.PathBuffer item = pathBuffer.Item

		        aiMoveShared.SetWaypoint()

		        System.Int32 length3 = pathBuffer.Length
		        aiMoveShared.HasNextWaypoint = False
		        return

		        System.Int32 length4 = pathBuffer.Length

		        ProjectM.Pathfinding.PathBuffer item2 = pathBuffer.Item

		        .SetNextWaypoint()
		        return
		    endif
            
		    aiMoveShared.HasWaypoint = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	static System.Boolean TryGetTargetPositionFromPositionOrEntity(ProjectM.AiMove_Server& aiMoveServer, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation, Unity.Mathematics.float2& targetPosition)

		if (aiMoveServer.TargettingMode != constant4)
		    Unity.Entities.Entity targetEntity_Ability = aiMoveServer.TargetEntity_Ability
		    ulong local4 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (NetworkedEntity == 0)
		    else
		    endif
            

		    [instruction error - managed method being called is null]
		    Unity.Entities.LookupCache m_Cache = getTranslation.m_Cache

		    System.Boolean boolean = ProjectM.AiUtility.TryGetTargetPositionFromNetworkedEntity()
		    return boolean
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	static Unity.Entities.Entity GetTargetEntity(ProjectM.AiMove_Server& aiMoveServer)
		Unity.Entities.Entity targetEntity_Ability = aiMoveServer.TargetEntity_Ability
		ulong local2 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)
		    Unity.Entities.Entity targetEntity_Movement = aiMoveServer.TargetEntity_Movement
		    return targetEntity_Movement
		endif
        
		Unity.Entities.Entity targetEntity_Ability2 = aiMoveServer.TargetEntity_Ability
		return targetEntity_Ability2



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AiMoveSystem_Server.<>GetEntityQuery_ForAiMove_RotateTowardsMouse_From()
		this.<>AiMove_RotateTowardsMouse_entityQuery = constant3

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.AiMoveSystem_Server.<>GetEntityQuery_ForWriteInterpolationData_From()
		this.<>WriteInterpolationData_entityQuery = constant5

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.AiMoveSystem_Server.<>GetEntityQuery_ForServerPopPathBufferJob_From()
		this.<>ServerPopPathBufferJob_entityQuery = constant7

		Unity.Entities.EntityQuery entityQuery4 = ProjectM.AiMoveSystem_Server.<>GetEntityQuery_ForServerCopyPathBufferToAiMoveJob_From()
		this.<>ServerCopyPathBufferToAiMoveJob_entityQuery = constant10
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local10[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local13[0] = componentType
		entityQueryDesc.All = local13

		[instruction error - managed method being called is null]
		this.<>UpdateCircleDirAndDistanceOnCast_entityQuery = constant30

		Unity.Entities.EntityQuery entityQuery5 = ProjectM.AiMoveSystem_Server.<>GetEntityQuery_ForUpdateSeekDistance_From()
		this.<>UpdateSeekDistance_entityQuery = constant33
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAiMove_RotateTowardsMouse_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.TargetDirection>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.BoolModificationBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiMove_Server>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ControlledBy>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForWriteInterpolationData_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.NetworkInterpolated_Shared>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiMove_Server>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeState>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForServerPopPathBufferJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Pathfinding.PathBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapCollision>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Velocity>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local9[0] = componentType5
		entityQueryDesc.None = local9

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForServerCopyPathBufferToAiMoveJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Pathfinding.PathBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AiMove_Shared>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiMove_Server>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapCollision>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[4] = componentType5
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local10[0] = componentType6
		entityQueryDesc.None = local10

		[instruction error - managed method being called is null]
		componentSystem. = constant44
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateCircleDirAndDistanceOnCast_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateSeekDistance_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AiMove_Server>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiMove_Shared>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()


