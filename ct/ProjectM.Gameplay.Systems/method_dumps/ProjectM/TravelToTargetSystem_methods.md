Type: TravelToTargetSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PostUpdateBarrier orCreateSystem = world.GetOrCreateSystem<ProjectM.PostUpdateBarrier>()
		this._BarrierSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CurveCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollection = orCreateSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSystem
	System.Void OnUpdate()

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)
		ProjectM.CurveCollectionSystem _CurveCollection = this._CurveCollection

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Jobs.JobHandle dependency = .Dependency

		.ScheduleTimeInitialize()
		Unity.Entities.EntityQuery <>TravelToTargetJob_entityQuery = this.<>TravelToTargetJob_entityQuery
		  = dependency.
		this. = constant14
		  = dependency.
		this. = 
		  = dependency.
		this. = constant14
		  = dependency.
		this. = 
		  = dependency.
		this. = constant14
		  = dependency.
		this. = 
		  = dependency.
		this. = constant14
		this. = 

		if (_CurveCollection == 0)
		    this. = constant15

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.TravelToTargetSystem/ProjectM.<>c__DisplayClass_TravelToTargetJob>()

		    base.set_Dependency()
		    ProjectM.PostUpdateBarrier _BarrierSystem = this._BarrierSystem

		    Unity.Jobs.JobHandle dependency2 = .Dependency

		    _BarrierSystem.AddJobHandleForProducer()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.TravelToTargetSystem.<>GetEntityQuery_ForTravelToTargetJob_From()
		this.<>TravelToTargetJob_entityQuery = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTravelToTargetJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.TravelToTarget>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.LifeTime>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Age>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()


