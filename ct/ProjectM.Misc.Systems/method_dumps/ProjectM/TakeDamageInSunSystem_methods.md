Type: TakeDamageInSunSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PostUpdateBarrier existingSystem = world.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._HealthChangeBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.DestroyBarrier existingSystem3 = world3.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.Terrain.TerrainManager existingSystem5 = world5.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem5

		base.RequireSingletonForUpdate<ProjectM.Sun>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerBalanceSettings = constant28
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x12D0
		ulong local3 = 0
		System.Int64 local4 = 664
		ulong local5 = 0
		System.Int32 120 = 120
		ulong local6 = 0
		System.Int64 local7 = 136
		ulong local8 = 0
		ulong local9 = 0
		System.Int64 local10 = 512
		ulong local11 = 0

		Unity.Entities.World local12 = base.World
		ulong local13 = 0

		System.Boolean local14 = ProjectM.WorldUtility.IsServerWorld(local12) //(World world)
		ulong local15 = 0

		ProjectM.SyncedServerDebugSettings local16 = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean local17 = local16.AllWaypointsUnlocked
		System.Boolean local18 = local16.EveryoneIsAdmin
		System.Boolean local19 = local16._Initialized
		ProjectM.PrefabCollectionSystem local20 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local21 = local20._PrefabGuidToEntityMap
		ulong local22 = 0

		Unity.Entities.World local23 = base.World
		ulong local24 = 0

		Unity.Core.TimeData local25 = local23.Time
		ulong local26 = 0

		Unity.Entities.World local27 = base.World
		ulong local28 = 0

		Unity.Core.TimeData local29 = local27.Time
		System.Single local30 = local29.DeltaTime
		ProjectM.PostUpdateBarrier local31 = this._HealthChangeBarrier
		ulong local32 = 0

		[instruction error - managed method being called is null]
		ProjectM.SpawnBarrier local34 = this._SpawnBarrier
		ulong local35 = 0

		[instruction error - managed method being called is null]
		ProjectM.DestroyBarrier local37 = this._DestroyBarrier
		ulong local38 = 0

		[instruction error - managed method being called is null]
		ProjectM.Terrain.TerrainManager local40 = this._TerrainManager
		ulong local41 = 0

		ProjectM.Terrain.TerrainChunkLookup local42 = .GetChunksAndComplete()
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> local44 = this._ServerBalanceSettings
		ulong local45 = 0

		ProjectM.ServerGameBalanceSettings local46 = ProjectM.ServerGameBalanceSettings.Get()
		System.Int64 local47 = 0x5E8
		System.Int64 local48 = 0x70000000
		System.Int64 local49 = 0x38000000
		local49 += constant33
		ulong local52 = 0

		if (constant33 == 0)
		endif
        
		ulong local54 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local55 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int64 local56 = 2
		System.Int32 local57 = local55.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.TakeDamageInSunSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant12
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant22 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant22' (constant value of type System.UInt16)}, local10, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.TakeDamageInSunSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		ulong local16 = 0
		System.Int32 constant24 = 1
		ulong local17 = 0
		this.<>OnUpdate_LambdaJob1_entityQuery = constant25

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant24' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.TakeDamageInSunSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob2_From()
		ulong local21 = 0
		System.Int32 constant28 = 1
		ulong local22 = 0
		this.<>OnUpdate_LambdaJob2_entityQuery = constant29

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant28' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sun>()
		local24[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_Sun_9 = constant38
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.TakeDamageInSun>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TakeDamageInSunDebuffState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.TakeDamageInSun>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TakeDamageInSunDebuffState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.SunDamageDebuff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Buff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000013A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


