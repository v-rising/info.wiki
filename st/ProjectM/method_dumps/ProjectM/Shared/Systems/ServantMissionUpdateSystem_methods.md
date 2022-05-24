Type: ServantMissionUpdateSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._BalanceSettings = constant12

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3
		ulong local13 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local14 = 0
		this._ServantList = local13
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._CachedTeamsChecked = local14

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._ServantMissionSettingsAccessor = constant30

		Unity.Entities.World world4 = base.World

		ProjectM.PostUpdateBarrier existingSystem4 = world4.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._PostUpdateBarrier = existingSystem4
		ulong local21 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._ServantsToDebuff = local21
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x1610
		ulong local3 = 0
		System.Int64 local4 = 376
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 0x6D8
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 88 = 88
		ulong local10 = 0
		System.Int64 local11 = 0x658

		System.Boolean local12 = .HasSingleton()

		if (local12 != False)

		    T local13 = .GetSingleton()
		      = .
		      = .
		      = .

		    Unity.Entities.Entity local16 = .GetSingletonEntity()
		    ProjectM.GameDataSystem local17 = this._GameDataSystem
		    ProjectM.PrefabCollectionSystem local18 = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local19 = local18._PrefabGuidToEntityMap

		    ProjectM.ServerTime local20 = .GetSingleton<ProjectM.ServerTime>()
		    ulong local22 = 0

		    Unity.Mathematics.Random local23 = ProjectM.RandomHelper.Create()
		    ProjectM.PostUpdateBarrier local24 = this._PostUpdateBarrier
		    ulong local25 = 0

		    [instruction error - managed method being called is null]
		    ulong local27 = 0

		    ProjectM.BuffUtility/GetBuffComponentsFuncs local28 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		    System.Int64 local29 = 2
		    System.Int32 local30 = local28.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ActiveServantMission>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant28 = 1
		this.<>FinishMissionJob_entityQuery = constant27

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FinishMissionJob", {'constant28' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FinishMissionJob_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local11[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_48 = constant39
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFinishMissionJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ActiveServantMission>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


