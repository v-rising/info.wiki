Type: AlertSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local4 = 0
		ulong local9 = 0
		ulong local10 = 0

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		if (_Initialized == False)

		    Unity.Core.TimeData time = base.Time
		    System.Single deltaTime = time.DeltaTime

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
		    else
		        System.Int64 local34 = 1
		    endif
            

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    Unity.Jobs.JobHandle dependency = .Dependency

		    .ScheduleTimeInitialize()
		    Unity.Entities.EntityQuery <>Remove_entityQuery = this.<>Remove_entityQuery

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_Remove>()

		    base.set_Dependency()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		    Unity.Jobs.JobHandle dependency2 = .Dependency
		    ulong local52 = 0

		    .ScheduleTimeInitialize()
		    Unity.Entities.EntityQuery <>AggregateRadii_entityQuery = this.<>AggregateRadii_entityQuery

		    Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AggregateRadii>()

		    base.set_Dependency()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities3 = base.Entities

		    Unity.Jobs.JobHandle dependency3 = .Dependency

		    .ScheduleTimeInitialize()
		    Unity.Entities.EntityQuery <>AddNewFromVicinity_entityQuery = this.<>AddNewFromVicinity_entityQuery

		    Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity>()

		    base.set_Dependency()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities4 = base.Entities

		    Unity.Jobs.JobHandle dependency4 = .Dependency

		    .ScheduleTimeInitialize()
		    Unity.Entities.EntityQuery <>CalculateAlertValues_entityQuery = this.<>CalculateAlertValues_entityQuery

		    Unity.Jobs.JobHandle jobHandle4 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_CalculateAlertValues>()

		    base.set_Dependency()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities5 = base.Entities

		    Unity.Jobs.JobHandle dependency5 = .Dependency
		    ulong local90 = 0

		    .ScheduleTimeInitialize(this) //(AlertSystem componentSystem)
		    Unity.Entities.EntityQuery <>SortAndSetTarget_entityQuery = this.<>SortAndSetTarget_entityQuery

		    Unity.Jobs.JobHandle jobHandle5 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget>()

		    base.set_Dependency()
		    return
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities6 = base.Entities
		ulong local99 = 0

		.ScheduleTimeInitialize(this) //(AlertSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local103 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_180EA69A8
        endif
		 += 8

		INSN_180EA69A8:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(local99, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local99) //(IntPtr markerPtr)

		if (constant100 == 0)
            goto INSN_180EA6921
        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem
	static System.Boolean IsInRange(ProjectM.GainAlertByVicinity& gainAlertByVicinity, Unity.Mathematics.float3& candidatePosition, ProjectM.Aggroable& candidateAggroable, Unity.Mathematics.float3& consumerPosition, Unity.Mathematics.float3& consumerDirection)

		[instruction error - managed method being called is null]

		if ( < )

		    [instruction error - managed method being called is null]

		    if ( <= )
		        System.Single single = candidatePosition.z

		        [instruction error - managed method being called is null]
		          = single.
		          = single.

		        [instruction error - managed method being called is null]
		          = single.

		        System.Single single2 = UnityEngine.Vector3.Angle()

		        if (single2 <= )
                    goto INSN_180EA5C3E
                endif
		    endif
            
		else
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem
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

	Declaring Type: ProjectM.AlertSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem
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

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AlertBuffer>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant41 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant41' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.AlertSystem.<>GetEntityQuery_ForRemove_From()
		this.<>Remove_entityQuery = constant45
		System.Int64 local22 = 1
		Unity.Entities.EntityQueryDesc[] local23 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local23[0] = entityQueryDesc2
		System.Int64 local26 = 3
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.GainAlertByVicinity>()
		local27[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AlertModifiers>()
		local27[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroCandidateBufferElement>()
		local27[2] = componentType5
		entityQueryDesc2.All = local27

		[instruction error - managed method being called is null]
		this.<>AggregateRadii_entityQuery = constant69

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.AlertSystem.<>GetEntityQuery_ForAddNewFromVicinity_From()
		this.<>AddNewFromVicinity_entityQuery = constant71

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.AlertSystem.<>GetEntityQuery_ForCalculateAlertValues_From()
		this.<>CalculateAlertValues_entityQuery = constant73

		Unity.Entities.EntityQuery entityQuery4 = ProjectM.AlertSystem.<>GetEntityQuery_ForSortAndSetTarget_From()
		System.Int64 local38 = 1
		this.<>SortAndSetTarget_entityQuery = constant74
		Unity.Entities.ComponentType[] local39 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local39[0] = componentType6

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_3 = constant83
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroConsumer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AlertBuffer>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemove_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AlertBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroBuffer>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAggregateRadii_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.GainAlertByVicinity>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AlertModifiers>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroCandidateBufferElement>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAddNewFromVicinity_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[9]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AlertModifiers>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AlertBuffer>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.GainAlertByVicinity>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[6] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroCandidateBufferElement>()
		local4[7] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroBuffer>()
		local4[8] = componentType9
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local14[0] = componentType10
		entityQueryDesc.None = local14

		[instruction error - managed method being called is null]
		componentSystem. = constant56
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCalculateAlertValues_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[7]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AlertBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GainAlertByVicinity>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AlertModifiers>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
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

	Declaring Type: ProjectM.AlertSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSortAndSetTarget_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroConsumer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AlertBuffer>()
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

	Declaring Type: ProjectM.AlertSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000000AA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


