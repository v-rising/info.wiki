Type: DisableWhenNoPlayersInRangeSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ToggleDisabledEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local3[1] = componentType2

		Unity.Entities.Entity entity = .CreateEntity(local3) //(ComponentType[] types)
		this._EventPrefab = entity
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ToggleDisabledEvent>()
		local14[0] = componentType3

		[instruction error - managed method being called is null]
		this._LastFrameEventQuery = constant42

		Unity.Entities.World world = base.World

		ProjectM.StartSimulationGroupBarrier existingSystem = world.GetExistingSystem<ProjectM.StartSimulationGroupBarrier>()
		this._StartSimulationGroupBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Network.UserActivityGridSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Network.UserActivityGridSystem>()
		this._UserActivityGridSystem = existingSystem2
		ulong local23 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._EnableEntities = local23
		Unity.Entities.EntityQueryDesc[] local24 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisableWhenNoPlayersInRange>()
		local27[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local27[1] = componentType5
		entityQueryDesc.All = local27
		Unity.Entities.ComponentType[] local30 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local30[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local30[1] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Attach>()
		local30[2] = componentType8
		entityQueryDesc.None = local30

		if (componentType8 != 0)
		    local24[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this._DisableEntityQuery = constant81
		    Unity.Entities.EntityQueryDesc[] local35 = new Unity.Entities.EntityQueryDesc[1]
		    Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		    entityQueryDesc2..ctor()
		    Unity.Entities.ComponentType[] local38 = new Unity.Entities.ComponentType[4]

		    Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledDueToNoPlayersInRange>()
		    local38[0] = componentType9

		    Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisableWhenNoPlayersInRange>()
		    local38[1] = componentType10

		    Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		    local38[2] = componentType11

		    Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		    local38[3] = componentType12
		    entityQueryDesc2.All = local38
		    Unity.Entities.ComponentType[] local43 = new Unity.Entities.ComponentType[2]

		    Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		    local43[0] = componentType13

		    Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DisabledDueToInactivity>()
		    local43[1] = componentType14
		    entityQueryDesc2.None = local43

		    if (componentType14 == 0)
                goto INSN_1849D12C5
            endif
		    local35[0] = entityQueryDesc2

		    [instruction error - managed method being called is null]
		    ulong local47 = 0
		    this._EnableEntityQuery = constant111

		    System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		    System.String string = System.IO.Path.Combine(streamingAssetsPath, "FallbackToOldEnable.txt") //(String path1, String path2)

		    System.Boolean boolean = System.IO.File.Exists(string) //(String path)
		    System.Boolean local53 = boolean == False
		    this._SpreadOutEnableJob = local53
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ProjectM.StartSimulationGroupBarrier _StartSimulationGroupBarrier = this._StartSimulationGroupBarrier

		EntityCommandBufferSafe entityCommandBufferSafe = .CreateCommandBufferSafeForNextFrame()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    Unity.Entities.EntityQuery _LastFrameEventQuery = this._LastFrameEventQuery

		    .DestroyEntity(_LastFrameEventQuery) //(EntityQuery entityQuery)
		endif
        

		.Clear()
		Unity.Collections.NativeQueue`1<Unity.Entities.Entity> _EnableEntities = this._EnableEntities

		Unity.Collections.NativeQueue`1/ParallelWriter<T> parallelWriter = .AsParallelWriter()

		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> bufferFromEntity = .GetBufferFromEntity<Unity.Entities.LinkedEntityGroup>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.AttachedBuffer>()
		  = bufferFromEntity2.

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Disabled> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.Disabled>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.WasDisabledBeforeNoPlayersInRange> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.WasDisabledBeforeNoPlayersInRange>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Behaviours.BehaviourTreeInstance> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Behaviours.BehaviourTreeInstance>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DestroyWhenNoCharacterNearbyAfterDuration> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.DestroyWhenNoCharacterNearbyAfterDuration>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		Unity.Entities.Entity _EventPrefab = this._EventPrefab
		ProjectM.Network.UserActivityGridSystem _UserActivityGridSystem = this._UserActivityGridSystem

		ProjectM.Network.UserActivityGrid userActivityGrid = .GetUserActivityGrid()
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> bitMaskGrid = userActivityGrid.BitMaskGrid
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> userPositionFromUserIndex = userActivityGrid.UserPositionFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntityFromUserIndex = userActivityGrid.UserEntityFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> controlledEntityFromUserIndex = userActivityGrid.ControlledEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> userEntityNetworkIdFromUserIndex = userActivityGrid.UserEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> controlledEntityNetworkIdFromUserIndex = userActivityGrid.ControlledEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> inputDataEntityNetworkIdFromUserIndex = userActivityGrid.InputDataEntityNetworkIdFromUserIndex
		Unity.Mathematics.float2 offset = userActivityGrid.Offset

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local59 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>DebugLogDisabledEntitiesJob_entityQuery = this.<>DebugLogDisabledEntitiesJob_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>DebugLogDisabledEntitiesJob_profilerMarker = this.<>DebugLogDisabledEntitiesJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob>(local59, <>DebugLogDisabledEntitiesJob_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local59) //(IntPtr markerPtr)

		if (constant67 != 0)
            goto INSN_1849D1ECA
        endif

		.WriteToDisplayClass()

		System.Int32 int32 = .CalculateChunkCount()
		System.Int64 local71 = 30

		.UpdateChunkRange(int32, local71, 1) //(Int32 chunkCountInQuery, Int32 frameRate, Single updateFrequency)

		Unity.Entities.EntityTypeHandle entityTypeHandle = .GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.CanPreventDisableWhenNoPlayersInRange> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.CanPreventDisableWhenNoPlayersInRange>()

		Unity.Jobs.JobHandle dependency = .Dependency

		if (constant67 != 0)
            goto INSN_1849D1AB0
        endif

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.DisableWhenNoPlayersInRangeSystem/DisableEntitiesJob>()

		.set_Dependency()

		System.Int32 int322 = .CalculateChunkCount()
		System.Int64 local91 = 30

		.UpdateChunkRange(int322, local91, 1) //(Int32 chunkCountInQuery, Int32 frameRate, Single updateFrequency)

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = .GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle3 = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.DisableWhenNoPlayersInRangeSystem/EnableEntitiesJob>()

		.set_Dependency()

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency3 = .Dependency

		.ScheduleTimeInitialize()

		if (constant67 != 0)
            goto INSN_1849D1DB0
        endif

		Unity.Jobs.JobHandle jobHandle3 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_CreateEnableEventsJob>()

		.set_Dependency()

		Unity.Jobs.JobHandle dependency4 = .Dependency

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()

		INSN_1849D1ECA:



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem
	static System.Void Disable(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity entity, ProjectM.DisableWhenNoPlayersInRangeSystem/Input& input)

		System.Boolean boolean = input.HasComponent(entity) //(Entity entity)
		ulong local5 = 0

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = input.Item

		    System.Int32 length = input.Length

		    if (length <= 0)
                goto INSN_1849D062F
            endif

		    Unity.Entities.LinkedEntityGroup item2 = input.Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)

		        ProjectM.DisableWhenNoPlayersInRangeSystem.DisableEntity()
		    endif
            
		    local5 += 1

		    System.Int32 length2 = .Length
		else

		    ProjectM.DisableWhenNoPlayersInRangeSystem.DisableEntity()
		endif
        

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1849D0707
        endif

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_1849D0707
        endif

		T item4 = .Item
		  = .

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 != False)
            goto INSN_1849D06EF
        endif

		ProjectM.DisableWhenNoPlayersInRangeSystem.DisableEntity()

		INSN_1849D06EF:
		local5 += 1

		System.Int32 length4 = .Length

		INSN_1849D0707:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem
	static System.Void DisableEntity(EntityCommandBufferSafe commandBuffer, ProjectM.DisableWhenNoPlayersInRangeSystem/Input& input, Unity.Entities.Entity entity)
		Unity.Entities.Entity eventPrefab = input.EventPrefab
		ulong local4 = 0

		Unity.Entities.Entity entity = commandBuffer.Instantiate(eventPrefab) //(Entity e)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 != False)
		endif
        

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem
	static System.Void Enable(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity entity, ProjectM.DisableWhenNoPlayersInRangeSystem/Input& input)

		System.Boolean boolean = input.HasComponent(entity) //(Entity entity)
		ulong local5 = 0

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = input.Item

		    System.Int32 length = input.Length

		    if (length <= 0)
                goto INSN_1849D09EF
            endif

		    Unity.Entities.LinkedEntityGroup item2 = input.Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)

		        ProjectM.DisableWhenNoPlayersInRangeSystem.EnableEntity()
		    endif
            
		    local5 += 1

		    System.Int32 length2 = .Length
		else

		    ProjectM.DisableWhenNoPlayersInRangeSystem.EnableEntity()
		endif
        

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1849D0AC7
        endif

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_1849D0AC7
        endif

		T item4 = .Item
		  = .

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 != False)
            goto INSN_1849D0AAF
        endif

		ProjectM.DisableWhenNoPlayersInRangeSystem.EnableEntity()

		INSN_1849D0AAF:
		local5 += 1

		System.Int32 length4 = .Length

		INSN_1849D0AC7:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem
	static System.Void EnableEntity(EntityCommandBufferSafe commandBuffer, ProjectM.DisableWhenNoPlayersInRangeSystem/Input& input, Unity.Entities.Entity entity)
		Unity.Entities.Entity eventPrefab = input.EventPrefab
		ulong local4 = 0

		Unity.Entities.Entity entity = commandBuffer.Instantiate(eventPrefab) //(Entity e)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 != False)
		endif
        

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.DisableWhenNoPlayersInRangeSystem.<>GetEntityQuery_ForDebugLogDisabledEntitiesJob_From()
		this.<>DebugLogDisabledEntitiesJob_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 constant14 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DebugLogDisabledEntitiesJob", {'constant14' (constant value of type System.UInt16)}, local7, local8) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DebugLogDisabledEntitiesJob_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDebugLogDisabledEntitiesJob_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledDueToNoPlayersInRange>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.Disabled>()
		local6[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.DestroyTag>()
		local6[1] = componentType3
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()


