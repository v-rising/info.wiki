Type: ServantMissionActionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3
		ulong local10 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local11 = 0
		this._ServantCoffinList = local10
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local12 = 0
		this._ServantList = local11
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local13 = 0
		this._AllServantsList = local12
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._CachedTeamsChecked = local13

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServantMissionSettingsAccessor = constant33

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant36

		Unity.Entities.World world4 = base.World

		ProjectM.PostUpdateBarrier existingSystem4 = world4.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._PostUpdateBarrier = existingSystem4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 232
		ulong local5 = 0
		System.Int64 local6 = 600
		ulong local7 = 0
		System.Int64 local8 = 640

		System.Boolean local9 = .HasSingleton()

		if (local9 != False)

		    System.Boolean local10 = .HasSingleton()

		    if (local10 != False)

		        T local11 = .GetSingleton()
		          = .
		          = .
		          = .

		        Unity.Entities.Entity local14 = .GetSingletonEntity()

		        T local15 = .GetSingleton()
		        ProjectM.Network.NetworkIdSystem local17 = this._NetworkIdSystem
		        ulong local18 = 0

		        Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> local19 = .GetNetworkIdMapAsync()
		        ulong local21 = 0

		        Unity.Jobs.JobHandle local22 = .Dependency
		        ulong local24 = 0

		        [instruction error - managed method being called is null]
		        ulong local26 = 0

		        base.set_Dependency()
		        ulong local27 = 0

		        ProjectM.SyncedServerDebugSettings local28 = ProjectM.SyncedServerDebugSettings.Get()
		        System.Boolean local29 = local28.AllWaypointsUnlocked
		        System.Boolean local30 = local28.EveryoneIsAdmin
		        System.Boolean local31 = local28._Initialized
		        ulong local32 = 0

		        ProjectM.SyncedServerDebugSettings local33 = ProjectM.SyncedServerDebugSettings.Get()
		        System.Boolean local34 = local33.AllWaypointsUnlocked
		        System.Boolean local35 = local33.EveryoneIsAdmin
		        System.Boolean local36 = local33._Initialized
		        ProjectM.PrefabCollectionSystem local37 = this._PrefabCollectionSystem
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local38 = local37._PrefabGuidToEntityMap
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> local39 = this._CachedTeamsChecked
		        ulong local40 = 0

		        ProjectM.TeamCheckerMain local41 = ProjectM.TeamCheckerMain.Create()
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> local43 = local41._TeamsChecked
		        ulong local44 = 0

		        ProjectM.SyncedServerDebugSettings local45 = ProjectM.SyncedServerDebugSettings.Get()
		        System.Boolean local46 = local45.AllWaypointsUnlocked
		        System.Boolean local47 = local45.EveryoneIsAdmin
		        System.Boolean local48 = local45._Initialized

		        System.Boolean local49 = .TryGetValue()
		        ProjectM.PostUpdateBarrier local50 = this._PostUpdateBarrier
		        ulong local51 = 0

		        [instruction error - managed method being called is null]

		        .Clear()

		        .Clear()

		        .Clear()
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> local53 = this._ServantCoffinList
		        ulong local54 = 0

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local55 = base.Entities
		        ulong local56 = 0
		        ulong local57 = 0

		        [instruction error - managed method being called is null]
		        ulong local58 = 0

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery local59 = this.<>OnUpdate_LambdaJob0_entityQuery
		        ulong local60 = 0

		        System.Boolean local61 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (local61 != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local62 = ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        ulong local63 = 0
		        Unity.Profiling.ProfilerMarker local64 = this.<>OnUpdate_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(local56, local59, local62) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		        System.Int64 local66 = 1
		        ulong local67 = 0

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local56) //(IntPtr markerPtr)

		        if (constant81 != 0)
                    goto INSN_181E58551
                endif

		        if (local66 == 0)
                    goto INSN_181E581A6
                endif
		        System.UInt32 local68 = local66 - 1

		        INSN_181E581A6:
		        ulong local69 = 0

		        [instruction error - managed method being called is null]
		        System.Int64 local70 = 1
		        Unity.Entities.ComponentType[] local71 = new Unity.Entities.ComponentType[1]

		        Unity.Entities.ComponentType local72 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		        local71[0] = local72
		        ulong local73 = 0

		        [instruction error - managed method being called is null]
		        System.Int64 local75 = 2

		        Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneData> local76 = .ToComponentDataArray<ProjectM.Terrain.MapZoneData>()
		        ulong local78 = 0

		        [instruction error - managed method being called is null]
		        ulong local79 = 0
		        System.Int64 local80 = 232
		        ulong local81 = 0

		        .ScheduleTimeInitialize()
		        ulong local82 = 0

		        .CompleteDependency()
		        ulong local83 = 0

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()
		        ulong local84 = 0

		        .Execute()
		        local68 += 1
		        System.Int64 local86 = 2
		        ulong local87 = 0

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant103 != 0)
                    goto INSN_181E5856C
                endif

		        if (local68 == 0)
                    goto INSN_181E58313
                endif
		        System.UInt32 local88 = local68 - 1
		        local68 = local88
		        if ( == 767) local68 = local88

		        INSN_181E58313:
		        ulong local89 = 0

		        .WriteToDisplayClass()
		        ulong local91 = 0

		        ProjectM.BuffUtility/GetBuffComponentsFuncs local92 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		        System.Int32 local93 = local92.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	static System.Boolean TryGetMissionIdForMapZone(Unity.Entities.EntityManager entityManager, ProjectM.Terrain.MapZoneId& mapZoneId, Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneData> mapZoneDatas, Unity.Entities.Entity userEntity, System.Boolean skipProgressionCheck, ProjectM.PrefabGUID& result)
		System.Int32 84 = 84
		ulong local7 = 0

		if ( == local7)
		    System.Byte zoneIndex = mapZoneId.ZoneIndex

		    System.Boolean boolean = ProjectM.ProgressionUtility.HasDiscoveredMapZone()

		    if (boolean == False)
                goto INSN_181E58717
            endif
		endif
        
		System.Int32 m_Length = mapZoneDatas.m_Length

		if (m_Length <= 0)
            goto INSN_181E58717
        endif
		ulong local12 = 0
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.Terrain.MapZoneId zoneId = .ZoneId
		System.Byte zoneIndex2 = zoneId.ZoneIndex
		System.Byte zoneIndex3 = mapZoneId.ZoneIndex

		[instruction error - managed method being called is null]

		if (zoneIndex3 != constant18)
            goto INSN_181E58747
        endif
		local12 += 1
		 += 84

		INSN_181E58717:
		ulong local19 = 0
		return local19

		INSN_181E58747:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	System.Boolean ValidateThroneAndServants(Unity.Entities.Entity throneEntity, Unity.Entities.Entity fromCharacter, ProjectM.TeamCheckerMain teamChecker)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = ProjectM.ClientEventValidation.CouldReasonablyInteractWith(fromCharacter, throneEntity, entityManager, teamChecker) //(Entity interactor, Entity interacted, EntityManager entityManager, TeamCheckerMain& teamChecker)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager2, throneEntity, local4) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)
		        ulong local13 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean2 == False)

		            Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		            System.Boolean boolean3 = .MoveNext()

		            if (boolean3 != False)

		                Unity.Entities.Entity current = .Current

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantConnectedCoffin>(entityManager3, current, local4) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean4 != False)

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()

		                    if (boolean5 != False)
		                        ulong local25 = 0

		                        [instruction error - managed method being called is null]

		                        [instruction error - managed method being called is null]

		                        if (boolean5 == False)

		                            [instruction error - managed method being called is null]

		                            if (boolean5 != False)
		                                ulong local28 = 0
		                                local6 += 1
		                            else
		                                ulong local30 = 0
		                                local6 += 1
		                            else
		                                ulong local32 = 0
		                                local6 += 1
		                            else
		                                ulong local34 = 0
		                                local6 += 1
		                            else
		                                local6 += 1
		                            endif
                                    

		                            .Dispose()

		                            if (constant34 != 0)
                                        goto INSN_181E58EE8
                                    endif

		                            if (local6 == 0)
                                        goto INSN_181E58ECA
                                    endif
		                            System.Int32 -1 = 4294967295

		                            if ( != 215)
                                        goto INSN_181E58ECA
                                    endif

		                            INSN_181E58ECA:
		                        else
		                            ulong local37 = 0
		                        endif
                                
		                        return local37

		                        INSN_181E58EE8:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantCoffinstation>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant30
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant40 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant40' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 2
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SendOnMissionEvent>()
		local24[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local24[1] = componentType3
		entityQueryDesc2.All = local24

		[instruction error - managed method being called is null]
		ulong local28 = 0
		ulong local29 = 0
		System.Int32 constant63 = 1
		this.<>SendOnMissionJob_entityQuery = constant62
		this._StartMissionEventQuery = constant64

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SendOnMissionJob", {'constant63' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SendOnMissionJob_profilerMarker = intPtr2
		System.Int64 local31 = 1
		Unity.Entities.EntityQueryDesc[] local32 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local32[0] = entityQueryDesc3
		System.Int64 local35 = 2
		Unity.Entities.ComponentType[] local36 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.AbortMissionEvent>()
		local36[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local36[1] = componentType5
		entityQueryDesc3.All = local36

		[instruction error - managed method being called is null]
		this.<>AbortMissionJob_entityQuery = constant87
		this._AbortMissionEventQuery = constant88
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local42 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local42, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local43 = 0
		ulong local44 = 0
		System.Int32 constant94 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("AbortMissionJob", {'constant94' (constant value of type System.UInt16)}, local43, local44) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>AbortMissionJob_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantCoffinstation>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSendOnMissionJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SendOnMissionEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAbortMissionJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.AbortMissionEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002528$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


