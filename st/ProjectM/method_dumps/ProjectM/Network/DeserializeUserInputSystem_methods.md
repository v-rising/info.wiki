Type: DeserializeUserInputSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DeserializeUserInputSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[8]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.User>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.ConnectedUser>()
		local1[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UserEntityNetworkState>()
		local1[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IncomingNetBuffer>()
		local1[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local1[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandDataProxy>()
		local1[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandBufferElement>()
		local1[6] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.UserDestroyedEntityBuffer>()
		local1[7] = componentType8

		[instruction error - managed method being called is null]
		this._IncomingUserInputsQuery = constant35

		Unity.Entities.World world = base.World

		ProjectM.DestroyBarrier orCreateSystem = world.GetOrCreateSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Network.NetworkIdSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = orCreateSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Network.PacketBookkeeperSystem orCreateSystem3 = world3.GetOrCreateSystem<ProjectM.Network.PacketBookkeeperSystem>()
		this._PacketBookkeeperSystem = orCreateSystem3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DeserializeUserInputSystem
	System.Void OnUpdate()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem
		ulong local2 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.ConnectedUser> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.ConnectedUser>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.DisconnectedTimer> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Network.DisconnectedTimer>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.UserEntityNetworkState> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Network.UserEntityNetworkState>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.InputCommandBufferElement> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Network.InputCommandBufferElement>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.IncomingNetBuffer> bufferTypeHandle3 = .GetBufferTypeHandle<ProjectM.Network.IncomingNetBuffer>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.UserDestroyedEntityBuffer> bufferTypeHandle4 = .GetBufferTypeHandle<ProjectM.Network.UserDestroyedEntityBuffer>()
		ProjectM.Network.PacketBookkeeperSystem _PacketBookkeeperSystem = this._PacketBookkeeperSystem

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.IncomingClientMessage> bufferTypeHandle5 = .GetBufferTypeHandle<ProjectM.Network.IncomingClientMessage>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.ServerNetworkState> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.Network.ServerNetworkState>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Controller> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.Controller>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.DestroyedEntity> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.DestroyedEntity>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.FrameChanged> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.FrameChanged>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.UpToDateUserBitMask> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.UpToDateUserBitMask>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Server> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.AbilityBar_Server>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Interactor> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Interactor>()
		ProjectM.DestroyBarrier _DestroyBarrier = this._DestroyBarrier
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity5.m_Cache

		[instruction error - managed method being called is null]

		EntityCommandBufferSafe/ParallelWriter parallelWriter = .AsParallelWriter()

		Unity.Jobs.JobHandle dependency2 = .Dependency
		  = dependency2.
		this. = constant81
		  = dependency2.
		this. = m_Cache
		  = dependency2.
		this. = constant81
		  = dependency2.
		this. = m_Cache
		  = dependency2.
		this. = constant81
		  = dependency2.
		this. = m_Cache
		  = dependency2.
		this. = constant81
		this. = m_Cache

		if (_DestroyBarrier == 0)
		    this. = constant82

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Network.DeserializeUserInputSystem/DeserializeUserInputJob>()

		    base.set_Dependency()
		    ProjectM.DestroyBarrier _DestroyBarrier2 = this._DestroyBarrier

		    Unity.Jobs.JobHandle dependency3 = .Dependency

		    _DestroyBarrier2.AddJobHandleForProducer()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DeserializeUserInputSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DeserializeUserInputSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


