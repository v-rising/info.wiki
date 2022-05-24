Type: InteractSystemHUD


	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._BalanceSettings = constant18
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD
	System.Void OnUpdate()
		System.Int64 local1 = 0x16A0
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local5 = 0x798
		ulong local6 = 0
		System.Int64 local7 = 152
		ulong local8 = 0
		ulong local9 = 0
		System.Int64 local10 = 0x7A8
		ProjectM.UI.UIDataSystem local11 = this._UIDataSystem
		ulong local12 = 0

		System.Boolean local13 = .HasLocalControlled

		if (local13 != False)
		    ProjectM.UI.UIDataSystem local14 = this._UIDataSystem
		    Unity.Entities.Entity local15 = local14.LocalUser.ControlledEntity
		    ProjectM.UI.UIDataSystem/LocalUserData local16 = local14.LocalUser
		    ulong local17 = 0

		    Unity.Entities.World local18 = base.World
		    ulong local19 = 0

		    ProjectM.UI.HUDMenuType local20 = ProjectM.UI.HUDMenuManager.GetCurrentMenu(local18) //(World clientWorld)
		    ulong local21 = 0
		    ulong local22 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)
		    ProjectM.GameDataSystem local23 = this._GameDataSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> local24 = local23.<ItemHashLookupMap>k__BackingField
		    System.Int64 local25 = 1

		    Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> local26 = .GetBufferFromEntity<ProjectM.UnlockedWaypointElement>()
		      = local26.
		    System.Int64 local28 = 1

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> local29 = .GetComponentDataFromEntity<ProjectM.ChunkWaypoint>()
		    Unity.Entities.LookupCache local31 = local29.m_Cache
		    ulong local32 = 0

		    ProjectM.SyncedServerDebugSettings local33 = ProjectM.SyncedServerDebugSettings.Get()
		    System.Boolean local35 = local33.AllWaypointsUnlocked
		    System.Boolean local36 = local33.EveryoneIsAdmin
		    System.Boolean local37 = local33._Initialized
		    SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> local38 = this._BalanceSettings
		    ulong local39 = 0

		    ProjectM.ServerGameBalanceSettings local40 = ProjectM.ServerGameBalanceSettings.Get()
		    System.Int64 local41 = 0x5E8
		    ulong local42 = 0
		    System.Int64 local43 = 2

		    ..ctor()

		    ..ctor()
		    ulong local44 = 0

		    ProjectM.TeamChecker local45 = ProjectM.TeamChecker.Create()
		    System.Int32 local46 = local45._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ChunkWaypoint>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant37' (constant value of type System.UInt16)}, local11, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.InteractSystemHUD.<>GetEntityQuery_ForGoToHUDMenu_From()
		this.<>GoToHUDMenu_entityQuery = constant39
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local19 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local19, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		System.Int32 constant45 = 1
		ulong local20 = 0
		ulong local21 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GoToHUDMenu", {'constant45' (constant value of type System.UInt16)}, local20, local21) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GoToHUDMenu_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ChunkWaypoint>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGoToHUDMenu_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.GoToHUDMenu>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellTarget>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()


