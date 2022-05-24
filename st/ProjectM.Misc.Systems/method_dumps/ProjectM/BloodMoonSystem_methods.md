Type: BloodMoonSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.DestroyBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3

		base.RequireSingletonForUpdate<ProjectM.DayNightCycle>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerBalanceSettings = constant20
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int64 local3 = 544
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 432

		ProjectM.DayNightCycle local7 = .GetSingleton<ProjectM.DayNightCycle>()
		System.Single local9 = local7.DayNightCycleStartTime
		System.Single local10 = local7.MorningMoodTransitionDurationBeforeSunrise
		System.Single local11 = local7.MorningShadowTransitionDurationBeforeSunrise
		System.Single local12 = local7.DurationBeforeSunDamageAfterSunrise
		System.Int32 local13 = local7.BloodMoonFrequency_Min
		ProjectM.DayTimeSpan local14 = local7.DayTimeSpan
		System.Int32 local15 = local7.AmbientBiome
		ProjectM.PrefabCollectionSystem local16 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local17 = local16._PrefabGuidToEntityMap
		ulong local18 = 0

		Unity.Entities.World local19 = base.World
		ulong local20 = 0

		Unity.Core.TimeData local21 = local19.Time
		ulong local22 = 0

		Unity.Entities.World local23 = base.World
		ulong local24 = 0

		Unity.Core.TimeData local25 = local23.Time
		ProjectM.SpawnBarrier local26 = this._SpawnBarrier
		ulong local27 = 0

		[instruction error - managed method being called is null]
		ProjectM.DestroyBarrier local29 = this._DestroyBarrier
		ulong local30 = 0

		[instruction error - managed method being called is null]
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> local32 = this._ServerBalanceSettings
		ulong local33 = 0

		ProjectM.ServerGameBalanceSettings local34 = ProjectM.ServerGameBalanceSettings.Get()
		ulong local35 = 0

		ProjectM.TimeOfDay local36 = .TimeOfDay

		if (local36 == 2)
		    ulong local37 = 0

		    System.Boolean local38 = .IsBloodMoonDay()
		    System.Int64 local39 = 1
		endif
        
		ulong local40 = 0
		System.Int64 local41 = 376

		if ( == local4)
            goto INSN_1811A0170
        endif
		ulong local42 = 0

		ProjectM.BuffUtility/GetBuffComponentsFuncs local43 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		System.Int64 local44 = 2
		System.Int32 local45 = local43.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.BloodMoonBuff>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BloodMoonBuffState>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant41 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant41' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local21[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_3 = constant49
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.BloodMoonBuff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BloodMoonBuffState>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000031$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


