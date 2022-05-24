Type: GatherAggroCandidatesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.GatherAggroCandidatesSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CollisionDetectionSystem_Server orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionDetectionSystem_Server>()
		this._CollisionDetectionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world2.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world3 = base.World

		ProjectM.FactionLookupSystem existingSystem2 = world3.GetExistingSystem<ProjectM.FactionLookupSystem>()
		this._FactionLookupSystem = existingSystem2

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerGameBalanceSettingsAccessor = constant27
		Unity.Entities.EntityQueryDesc[] local13 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local16[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroCandidateBufferElement>()
		local16[1] = componentType2
		entityQueryDesc.All = local16
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GainAggroByVicinity>()
		local19[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GainAlertByVicinity>()
		local19[1] = componentType4
		entityQueryDesc.Any = local19
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Dead>()
		local22[0] = componentType5
		entityQueryDesc.None = local22

		if (componentType5 != 0)
		    local13[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this._Query = constant62
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GatherAggroCandidatesSystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x1070
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local5 = 608
		ulong local6 = 0
		System.Int64 local7 = 0x5E8
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local11 = base.Entities
		ulong local12 = 0
		ulong local13 = 0

		[instruction error - managed method being called is null]
		ulong local14 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local15 = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local16 = 0

		System.Boolean local17 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local17 != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local18 = ProjectM.GatherAggroCandidatesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local19 = 0
		Unity.Profiling.ProfilerMarker local20 = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.GatherAggroCandidatesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(local12, local15, local18) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local21 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local12) //(IntPtr markerPtr)

		if (constant31 != 0)
            goto INSN_182845DA5
        endif
		ulong local22 = 0

		ProjectM.SyncedServerDebugSettings local23 = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean local25 = local23.AllWaypointsUnlocked
		System.Boolean local26 = local23.EveryoneIsAdmin
		System.Boolean local27 = local23._Initialized

		if (local27 != False)
            goto INSN_182845D78
        endif
		ulong local28 = 0

		System.Boolean local29 = local26.HasSingleton()

		if (local29 == False)
            goto INSN_1828456A7
        endif

		ProjectM.ServerGameBalanceSettings local30 = .GetSingleton()
		System.Int64 local31 = 0x5E8
		ulong local32 = 0

		System.Boolean local33 = .IsVampirePvPEnabled()

		INSN_1828456A7:
		ulong local34 = 0

		System.Int32 local35 = .CalculateChunkCount()
		System.Int64 local37 = 30

		.UpdateChunkRange(local35, local37, 0.5) //(Int32 chunkCountInQuery, Int32 frameRate, Single updateFrequency)

		System.UInt32 local38 = .System.IConvertible.ToUInt32()
		ulong local39 = 0

		Unity.Jobs.JobHandle local40 = .Dependency
		ulong local42 = 0

		[instruction error - managed method being called is null]
		ulong local44 = 0

		.set_Dependency()
		ulong local45 = 0

		ProjectM.Terrain.TerrainChunkLookup local46 = .GetChunksAsync()
		ulong local47 = 0

		Unity.Jobs.JobHandle local48 = .Dependency
		ulong local50 = 0

		[instruction error - managed method being called is null]
		ulong local52 = 0

		.set_Dependency()
		  = local48.
		ulong local53 = 0
		System.Int64 local54 = 136

		System.Boolean local55 = .HasSingleton<ProjectM.DayNightCycle>()

		if (local55 == False)
            goto INSN_1828458D5
        endif

		ProjectM.DayNightCycle local56 = .GetSingleton<ProjectM.DayNightCycle>()
		System.Single local58 = local56.DayNightCycleStartTime
		System.Single local59 = local56.MorningMoodTransitionDurationBeforeSunrise
		System.Single local60 = local56.MorningShadowTransitionDurationBeforeSunrise
		System.Single local61 = local56.DurationBeforeSunDamageAfterSunrise
		System.Int32 local62 = local56.BloodMoonFrequency_Min
		ProjectM.DayTimeSpan local63 = local56.DayTimeSpan
		System.Int32 local64 = local56.AmbientBiome
		ulong local65 = 0

		ProjectM.TimeOfDay local66 = .TimeOfDay
		System.Int32 local67 = local66.value__

		INSN_1828458D5:
		System.Int64 local68 = 1
		ulong local69 = 0

		ProjectM.TeamChecker local70 = ProjectM.TeamChecker.CreateWithoutCache()
		System.Int64 local71 = 2
		System.Int32 local72 = local70._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.GatherAggroCandidatesSystem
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

	Declaring Type: ProjectM.GatherAggroCandidatesSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GatherAggroCandidatesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroCandidateBufferElement>()
		local7[0] = componentType
		entityQueryDesc.All = local7
		System.Int64 local9 = 1
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local10[0] = componentType2
		entityQueryDesc.None = local10

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant34
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local15 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local15, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.GatherAggroCandidatesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.GatherAggroCandidatesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.GatherAggroCandidatesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 constant44 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant44' (constant value of type System.UInt16)}, local19, local20) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local22 = 1
		Unity.Entities.ComponentType[] local23 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local23[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_4 = constant53
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GatherAggroCandidatesSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroCandidateBufferElement>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GatherAggroCandidatesSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000145$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


