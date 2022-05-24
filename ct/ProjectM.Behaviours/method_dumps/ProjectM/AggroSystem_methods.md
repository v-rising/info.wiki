Type: AggroSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant8

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._DayNightCycleAccessor = constant11

		Unity.Entities.World world = base.World

		ProjectM.FactionLookupSystem existingSystem = world.GetExistingSystem<ProjectM.FactionLookupSystem>()
		this._FactionLookupSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local6 = 0

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		if (_Initialized == False)
		    SingletonAccessor`1<ProjectM.ServerTime> _ServerTimeAccessor = this._ServerTimeAccessor

		    System.Double serverTime = ProjectM.AiUtility.GetServerTime(_ServerTimeAccessor) //(SingletonAccessor`1 accessor)
		    SingletonAccessor`1<ProjectM.DayNightCycle> _DayNightCycleAccessor = this._DayNightCycleAccessor

		    ProjectM.TimeOfDay timeOfDay = ProjectM.AiUtility.GetTimeOfDay(_DayNightCycleAccessor) //(SingletonAccessor`1 accessor)
		    ProjectM.FactionLookupSystem _FactionLookupSystem = this._FactionLookupSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Faction> _Map = _FactionLookupSystem._Map

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    Unity.Jobs.JobHandle dependency = .Dependency
		    ulong local32 = 0

		    .ScheduleTimeInitialize(this) //(AggroSystem componentSystem)
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()

		    base.set_Dependency()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		    Unity.Jobs.JobHandle dependency2 = .Dependency

		    .ScheduleTimeInitialize()
		    Unity.Entities.EntityQuery <>Remove_entityQuery = this.<>Remove_entityQuery

		    Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_Remove>()

		    base.set_Dependency()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities3 = base.Entities

		    Unity.Jobs.JobHandle dependency3 = .Dependency

		    .ScheduleTimeInitialize()
		    Unity.Entities.EntityQuery <>AddNewFromVicinity_entityQuery = this.<>AddNewFromVicinity_entityQuery

		    Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity>()

		    base.set_Dependency()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities4 = base.Entities

		    Unity.Jobs.JobHandle dependency4 = .Dependency
		    ulong local70 = 0

		    .ScheduleTimeInitialize(this) //(AggroSystem componentSystem)
		    Unity.Entities.EntityQuery <>AddNewFromAlert_entityQuery = this.<>AddNewFromAlert_entityQuery

		    Unity.Jobs.JobHandle jobHandle4 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromAlert>()

		    base.set_Dependency()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities5 = base.Entities

		    Unity.Jobs.JobHandle dependency5 = .Dependency

		    .ScheduleTimeInitialize()
		    Unity.Entities.EntityQuery <>CalculateAggroValues_entityQuery = this.<>CalculateAggroValues_entityQuery

		    Unity.Jobs.JobHandle jobHandle5 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_CalculateAggroValues>()

		    base.set_Dependency()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities6 = base.Entities

		    Unity.Jobs.JobHandle dependency6 = .Dependency

		    .ScheduleTimeInitialize()
		    Unity.Entities.EntityQuery <>SortAndSetTarget_entityQuery = this.<>SortAndSetTarget_entityQuery

		    Unity.Jobs.JobHandle jobHandle6 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget>()

		    base.set_Dependency()
		    return
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities7 = base.Entities
		ulong local114 = 0

		.ScheduleTimeInitialize(this) //(AggroSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local118 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_18268AE2C
        endif
		 += 8

		INSN_18268AE2C:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(local114, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local114) //(IntPtr markerPtr)

		if (constant114 != 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	static System.Boolean TryFindCurrentAggroTarget(Unity.Entities.Entity currentTarget, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> aggroBuffer, ProjectM.AggroBuffer& result)
		ulong local3 = 0

		System.Int32 length = aggroBuffer.Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_18268AF98
            endif
		    local3 += 1

		    System.Int32 length2 = aggroBuffer.Length
		endif
        
		ulong local11 = 0
		result.TaggedForRemovalTime = local11
		result.NextPlayerCombatBuffSpawnTime = local11
		result.Entity = local11
		result.ProximityValue = local11
		result.ExternalValue = local11
		result.IsPlayer = local11
		return local11

		INSN_18268AF98:
		result.TaggedForRemovalTime = 0
		result.Entity = 0
		result.ExternalValue = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	ProjectM.TimeOfDay GetTimeOfDay()

		System.Boolean boolean = base.HasSingleton<ProjectM.DayNightCycle>()

		if (boolean != False)

		    ProjectM.DayNightCycle singleton = .GetSingleton<ProjectM.DayNightCycle>()
		    System.Single dayNightCycleStartTime = singleton.DayNightCycleStartTime
		    System.Single morningMoodTransitionDurationBeforeSunrise = singleton.MorningMoodTransitionDurationBeforeSunrise
		    System.Single morningShadowTransitionDurationBeforeSunrise = singleton.MorningShadowTransitionDurationBeforeSunrise
		    System.Single durationBeforeSunDamageAfterSunrise = singleton.DurationBeforeSunDamageAfterSunrise
		    System.Int32 bloodMoonFrequency_Min = singleton.BloodMoonFrequency_Min
		    ProjectM.DayTimeSpan dayTimeSpan = singleton.DayTimeSpan
		    System.Int32 ambientBiome = singleton.AmbientBiome

		    ProjectM.TimeOfDay timeOfDay = .TimeOfDay
		    return timeOfDay
		endif
        
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroConsumer>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant41 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant41' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 2
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Dead>()
		local25[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local25[1] = componentType4
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant64

		Unity.Entities.EntityQuery entityQuery = ProjectM.AggroSystem.<>GetEntityQuery_ForRemove_From()
		this.<>Remove_entityQuery = constant66

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.AggroSystem.<>GetEntityQuery_ForAddNewFromVicinity_From()
		this.<>AddNewFromVicinity_entityQuery = constant68

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.AggroSystem.<>GetEntityQuery_ForAddNewFromAlert_From()
		this.<>AddNewFromAlert_entityQuery = constant70

		Unity.Entities.EntityQuery entityQuery4 = ProjectM.AggroSystem.<>GetEntityQuery_ForCalculateAggroValues_From()
		this.<>CalculateAggroValues_entityQuery = constant72

		Unity.Entities.EntityQuery entityQuery5 = ProjectM.AggroSystem.<>GetEntityQuery_ForSortAndSetTarget_From()
		System.Int64 local39 = 1
		this.<>SortAndSetTarget_entityQuery = constant73
		Unity.Entities.ComponentType[] local40 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local40[0] = componentType5

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_0 = constant82
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroConsumer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Dead>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemove_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroConsumer>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAddNewFromVicinity_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[8]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroConsumer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GainAggroByVicinity>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroModifiers>()
		local4[6] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroCandidateBufferElement>()
		local4[7] = componentType8
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local13[0] = componentType9
		entityQueryDesc.None = local13

		[instruction error - managed method being called is null]
		componentSystem. = constant53
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAddNewFromAlert_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroConsumer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GainAggroByAlert>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AlertBuffer>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local9[0] = componentType5
		entityQueryDesc.None = local9

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCalculateAggroValues_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[7]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroDamageHistoryBufferElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ExternalAggroBufferElement>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.FactionReference>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroDamageHistoryConfig>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local4[6] = componentType7
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local12[0] = componentType8
		entityQueryDesc.None = local12

		[instruction error - managed method being called is null]
		componentSystem. = constant50
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSortAndSetTarget_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroConsumer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000002F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


