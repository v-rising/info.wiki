Type: AggroSystem_HealthListener


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant7

		Unity.Entities.World world = base.World

		ProjectM.FactionLookupSystem existingSystem = world.GetExistingSystem<ProjectM.FactionLookupSystem>()
		this._FactionLookupSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 608
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 280
		ulong local8 = 0

		ProjectM.SyncedServerDebugSettings local9 = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean local11 = local9.AllWaypointsUnlocked
		System.Boolean local12 = local9.EveryoneIsAdmin
		System.Boolean local13 = local9._Initialized

		if (local13 == False)
		    SingletonAccessor`1<ProjectM.ServerTime> local14 = this._ServerTimeAccessor
		    ulong local15 = 0

		    System.Double local16 = ProjectM.AiUtility.GetServerTime(local14) //(SingletonAccessor`1 accessor)
		    ProjectM.FactionLookupSystem local17 = this._FactionLookupSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Faction> local18 = local17._Map
		    System.Int32 4 = 4
		    System.Int32 3 = 3

		    ..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		    ulong local19 = 0

		    ProjectM.TeamChecker local20 = ProjectM.TeamChecker.Create()
		    System.Int32 2 = 2
		    System.Int32 local21 = local20._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.StatChangeEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.StatChangeEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000020$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


