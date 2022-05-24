Type: StaticTransformUpdateSystem_ReactToSpawn_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server
	System.Void OnUpdate()
		System.Int32 80 = 80

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Jobs.JobHandle dependency = .Dependency
		System.Int32 80 = 80

		.ScheduleTimeInitialize(this) //(StaticTransformUpdateSystem_ReactToSpawn_Server componentSystem)
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		base.set_Dependency()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StaticTransformUpdateSystem_ReactToSpawn_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.Networked>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.StaticTransformCompatible>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[5] = componentType6
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant40
		return componentSystem
		throw new System.NullReferenceException()


