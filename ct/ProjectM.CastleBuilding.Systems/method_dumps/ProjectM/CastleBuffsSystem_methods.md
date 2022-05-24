Type: CastleBuffsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.DestroyBarrier existingSystem3 = world3.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem3

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerBalanceSettings = constant18
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x1580
		ulong local3 = 0
		System.Int64 local4 = 0x7B0
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 0x790

		System.Boolean local8 = base.HasSingleton<ProjectM.CastleBuffsSettings>()

		if (local8 != False)

		    ProjectM.CastleBuffsSettings local9 = .GetSingleton<ProjectM.CastleBuffsSettings>()
		    ProjectM.PrefabCollectionSystem local10 = this._PrefabCollectionSystem
		    ProjectM.SpawnBarrier local11 = this._SpawnBarrier
		    ulong local12 = 0

		    [instruction error - managed method being called is null]
		    ProjectM.DestroyBarrier local14 = this._DestroyBarrier
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    ulong local17 = 0

		    ProjectM.BuffUtility/GetBuffComponentsFuncs local18 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		    System.Int32 2 = 2
		    System.Int32 local19 = local18.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleHeartConnection>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Pylonstation>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local11 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local11, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuffsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local12, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuffsSettings>()
		local15[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_CastleBuffsSettings_0 = constant48
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuffsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleHeartConnection>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Pylonstation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


