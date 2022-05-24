Type: SendPacketSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ServerBootstrapSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.ServerBootstrapSystem>()
		this._ServerBootstrapSystem = orCreateSystem
		ProjectM.ServerBootstrapSystem _ServerBootstrapSystem = this._ServerBootstrapSystem

		System.Runtime.InteropServices.GCHandle gCHandle = System.Runtime.InteropServices.GCHandle.Alloc(_ServerBootstrapSystem) //(Object value)
		this._SendPacketGCHandle = gCHandle
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem
	System.Void OnDestroy()

		.Free()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem
	System.Void OnUpdate()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		Unity.Jobs.JobHandle dependency = base.Dependency

		this.ScheduleTimeInitialize(this, local5) //(SendPacketSystem componentSystem, <>c__DisplayClass4_0& displayClass)

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Network.SendPacketSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		base.set_Dependency()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UserNetBuffer>()
		local5[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.User>()
		local5[2] = componentType3
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant30
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SendPacketSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UserNetBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.User>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()


