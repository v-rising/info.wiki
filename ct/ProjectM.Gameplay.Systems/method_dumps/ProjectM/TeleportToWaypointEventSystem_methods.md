Type: TeleportToWaypointEventSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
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

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local13[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'TeleportationRequest' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local13[1] = componentType2

		Unity.Entities.Entity entity = .CreateEntity(local13) //(ComponentType[] types)
		this._TeleportationRequestPrefab = entity
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	System.Void OnUpdate()
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 80 = 80
		System.Int32 80 = 80
		ulong local9 = 0
		ulong local12 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()
		Unity.Entities.Entity _TeleportationRequestPrefab = this._TeleportationRequestPrefab

		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.UnlockedWaypointElement>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ChunkWaypoint>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettings = this._BalanceSettings

		ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>HandleTeleportToWaypointEvents_entityQuery = this.<>HandleTeleportToWaypointEvents_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>HandleTeleportToWaypointEvents_profilerMarker = this.<>HandleTeleportToWaypointEvents_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents>()
		System.Int64 local50 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant48 == 0)

		    if (local50 != 0)
		        System.UInt32 local52 = local50 - 1
		    endif
            

		    .WriteToDisplayClass()

		    [instruction error - managed method being called is null]
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local58 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_1822A024D
            endif
		     += 8

		    INSN_1822A024D:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToNetherEvents.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToNetherEvents>()
		    local50 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant65 != 0)
                goto INSN_1822A0614
            endif

		    if (local50 == 0)
                goto INSN_1822A02DC
            endif
		    System.UInt32 local64 = local50 - 1

		    INSN_1822A02DC:

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local70 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_1822A035A
            endif
		     += 8

		    INSN_1822A035A:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents>()
		    local64 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant82 != 0)
                goto INSN_1822A061F
            endif

		    if (local64 == 0)
                goto INSN_1822A03E5
            endif
		    System.UInt32 local76 = local64 - 1
		    local64 = local76
		    if ( == 617) local64 = local76

		    INSN_1822A03E5:

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local79 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local82 = 0

		    System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled3 == False)
                goto INSN_1822A0481
            endif
		     += 8

		    INSN_1822A0481:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents>(local79, <>HandleTeleportToWaypointEvents_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst4) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local79) //(IntPtr markerPtr)

		    if (constant97 != 0)
                goto INSN_1822A062A
            endif

		    .WriteToDisplayClass()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    .DestroyEntity()

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    .DestroyEntity()

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    .DestroyEntity()

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()
		    return
		    throw new System.NullReferenceException()
		endif
        

		INSN_1822A0614:

		INSN_1822A061F:

		INSN_1822A062A:



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportEvents_ToServer/TeleportToWaypointEvent>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>HandleTeleportToWaypointEvents_entityQuery = constant38
		this._TeleportToWaypointEventQuery = constant39
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local14 = 0
		ulong local15 = 0
		ulong local16 = 0
		System.Int32 constant45 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleTeleportToWaypointEvents", {'constant45' (constant value of type System.UInt16)}, local14, local16) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleTeleportToWaypointEvents_profilerMarker = intPtr
		System.Int64 local18 = 1
		Unity.Entities.EntityQueryDesc[] local19 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local19[0] = entityQueryDesc2
		System.Int64 local22 = 2
		Unity.Entities.ComponentType[] local23 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportEvents_ToServer/TeleportToNetherEvent>()
		local23[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local23[1] = componentType4
		entityQueryDesc2.All = local23

		[instruction error - managed method being called is null]
		this.<>HandleTeleportToNetherEvents_entityQuery = constant64
		this._TeleportToNetherEventQuery = constant65
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToNetherEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToNetherEvents.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToNetherEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant75 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleTeleportToNetherEvents", {'constant75' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleTeleportToNetherEvents_profilerMarker = intPtr2
		System.Int64 local36 = 1
		Unity.Entities.EntityQueryDesc[] local37 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local37[0] = entityQueryDesc3
		System.Int64 local40 = 2
		Unity.Entities.ComponentType[] local41 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportEvents_ToServer/DebugTeleportToEntityEvent>()
		local41[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local41[1] = componentType6
		entityQueryDesc3.All = local41

		[instruction error - managed method being called is null]
		this.<>HandleDebugTeleportToEntityEvents_entityQuery = constant94
		this._DebugTeleportToEntityEventQuery = constant95
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local47 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local47, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local51 = 0
		ulong local52 = 0
		System.Int32 constant105 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleDebugTeleportToEntityEvents", {'constant105' (constant value of type System.UInt16)}, local51, local52) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleDebugTeleportToEntityEvents_profilerMarker = intPtr3
		System.Int64 local54 = 1
		Unity.Entities.EntityQueryDesc[] local55 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local55[0] = entityQueryDesc4
		System.Int64 local58 = 2
		Unity.Entities.ComponentType[] local59 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportEvents_ToServer/DebugTeleportToNetherEvent>()
		local59[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local59[1] = componentType8
		entityQueryDesc4.All = local59

		[instruction error - managed method being called is null]
		this.<>HandleDebugTeleportToNetherEvents_entityQuery = constant124
		this._DebugTeleportToNetherEventQuery = constant125
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local65 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local65, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local69 = 0
		ulong local70 = 0
		System.Int32 constant135 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleDebugTeleportToNetherEvents", {'constant135' (constant value of type System.UInt16)}, local69, local70) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleDebugTeleportToNetherEvents_profilerMarker = intPtr4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleTeleportToWaypointEvents_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportEvents_ToServer/TeleportToWaypointEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleTeleportToNetherEvents_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportEvents_ToServer/TeleportToNetherEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleDebugTeleportToEntityEvents_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportEvents_ToServer/DebugTeleportToEntityEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleDebugTeleportToNetherEvents_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportEvents_ToServer/DebugTeleportToNetherEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	static System.Void Initialize$<>c__DisplayClass_HandleTeleportToNetherEvents_RunWithoutJobSystem_00000E42$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	static System.Void Initialize$<>c__DisplayClass_HandleDebugTeleportToEntityEvents_RunWithoutJobSystem_00000E4B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem
	static System.Void Initialize$<>c__DisplayClass_HandleDebugTeleportToNetherEvents_RunWithoutJobSystem_00000E54$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


