Type: MoveChunkOnLoad_PathWaypointBuffer


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveChunkOnLoad_PathWaypointBuffer
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.PathWaypointNode>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.SkipSubsceneTranslation>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._OffsetQuery = constant15

		base.RequireSingletonForUpdate<ProjectM.Terrain.ProcessChunkTask>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveChunkOnLoad_PathWaypointBuffer
	System.Void OnUpdate()

		ProjectM.Terrain.ProcessChunkTask singleton = .GetSingleton<ProjectM.Terrain.ProcessChunkTask>()
		  = singleton.
		  = singleton.
		  = singleton.

		Unity.Entities.World world = base.World

		ProjectM.Terrain.EndProcessAfterLoadBarrier orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.EndProcessAfterLoadBarrier>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.PathWaypointNode> componentTypeHandle = .GetComponentTypeHandle<ProjectM.PathWaypointNode>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.PathWaypointNodeWait> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.PathWaypointNodeWait>()
		Unity.Entities.EntityQuery _OffsetQuery = this._OffsetQuery

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.MoveChunkOnLoad_PathWaypointBuffer/OffsetDataJob>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		orCreateSystem.AddJobHandleForProducer()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveChunkOnLoad_PathWaypointBuffer
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveChunkOnLoad_PathWaypointBuffer
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.ProcessChunkTask>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ProcessChunkTask_3 = constant12
		return
		throw new System.NullReferenceException()


