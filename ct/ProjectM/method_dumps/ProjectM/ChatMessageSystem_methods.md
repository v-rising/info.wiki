Type: ChatMessageSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.ChatMessageEvent>()
		local4[0] = componentType

		[instruction error - managed method being called is null]
		this._ChatMessageQuery = constant18

		base.RequireForUpdate()
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local9[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local9[1] = componentType3

		[instruction error - managed method being called is null]
		this._UserQuery = constant29
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x1030
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 544
		ulong local7 = 0
		System.Int64 local8 = 336
		ProjectM.Network.NetworkIdSystem local9 = this._NetworkIdSystem
		ulong local10 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> local11 = .GetNetworkIdMapAsync()
		ulong local13 = 0

		Unity.Jobs.JobHandle local14 = .Dependency
		ulong local16 = 0

		[instruction error - managed method being called is null]
		ulong local18 = 0

		base.set_Dependency()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.User> local19 = .ToComponentDataArray<ProjectM.Network.User>()
		ulong local21 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> local22 = .ToEntityArray()
		ulong local24 = 0

		System.DateTimeOffset local25 = System.DateTimeOffset.UtcNow
		ulong local27 = 0

		System.Int64 local28 = .ToUnixTimeSeconds()

		if ( == local4)
		    ulong local29 = 0

		    Unity.Entities.EntityManager local30 = base.EntityManager

		    SingletonAccessor`1<T> local31 = SingletonAccessor`1.Create()

		    System.Boolean local33 = .HasSingleton()

		    if (local33 != False)

		        T local34 = .GetSingleton()
		        System.Int64 local35 = 0x5E8

		        ..ctor()
		        this._AllowGlobalChat = local4
		    endif
            
		    ulong local36 = 0

		    System.Boolean local37 = .Value
		    ulong local38 = 0
		    ulong local39 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)
		    System.Int64 local40 = 4
		    System.UInt32 local41 = local40 - 1

		    ..ctor()
		    ulong local42 = 0

		    ProjectM.TeamChecker local43 = ProjectM.TeamChecker.Create()
		    System.Int64 local44 = 2
		    System.Int32 local45 = local43._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ChatMessageEvent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>ChatMessageJob_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local11 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local11, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ChatMessageSystem/ProjectM.<>c__DisplayClass_ChatMessageJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ChatMessageJob", {'constant37' (constant value of type System.UInt16)}, local12, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ChatMessageJob_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChatMessageSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForChatMessageJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ChatMessageEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


