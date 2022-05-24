Type: PrioritizeSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.UserActivityGridSystem existingSystem = world.GetExistingSystem<ProjectM.Network.UserActivityGridSystem>()
		this._UserActivityGridSystem = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.Networked>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.AlwaysNetworked>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<Unity.Entities.DestroyTag>()
		local4[2] = componentType3

		[instruction error - managed method being called is null]
		this._AlwaysNetworkEntityQuery = constant31
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local9[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local9[1] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkedSettings>()
		local9[2] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.Exclude<ProjectM.Attached>()
		local9[3] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.Exclude<Unity.Entities.DestroyTag>()
		local9[4] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.Exclude<ProjectM.Network.AlwaysNetworked>()
		local9[5] = componentType9

		[instruction error - managed method being called is null]
		this._CloseToUserQuery = constant48
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local17[0] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkedSettings>()
		local17[1] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Attached>()
		local17[2] = componentType12

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AttachedDepth>()
		local17[3] = componentType13

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.Exclude<Unity.Entities.DestroyTag>()
		local17[4] = componentType14

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.Exclude<ProjectM.Network.AlwaysNetworked>()
		local17[5] = componentType15

		[instruction error - managed method being called is null]
		ulong local25 = 0
		this._AttachedQuery = constant67

		..ctor()
		this._AttachParentPrioritization = local25
		Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ConnectedUser>()
		local27[0] = componentType16

		[instruction error - managed method being called is null]
		this._UserQuery = constant76

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	Unity.Collections.NativeArray`1<ProjectM.Network.PrioritizeSystem/AttachParentPrioritization> GetAttachParentPrioritizationAsync(Unity.Jobs.JobHandle& dependency)
		  = dependency.
		il2cppMethodInfo. = 
		  = dependency.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	System.Void AddDependency(Unity.Jobs.JobHandle dependency)
		Unity.Jobs.JobHandle _Dependency = this._Dependency

		[instruction error - managed method being called is null]
		this._Dependency = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	System.Void OnUpdate()

		.Complete()
		ulong local13 = 0
		this._Dependency = local13
		this._Dependency.version = local13

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Jobs.JobHandle dependency = .Dependency

		.ScheduleTimeInitialize(this) //(PrioritizeSystem componentSystem)
		Unity.Entities.EntityQuery <>ClearUserBufferJob_entityQuery = this.<>ClearUserBufferJob_entityQuery

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_ClearUserBufferJob>()

		base.set_Dependency()

		Unity.Entities.World world = base.World

		ProjectM.AttachParentIdSystem existingSystem = world.GetExistingSystem<ProjectM.AttachParentIdSystem>()
		System.Int32 _CurrentIndex = existingSystem._CurrentIndex
		System.Int32 m_Length = this._AttachParentPrioritization.m_Length

		if (_CurrentIndex > m_Length)
		    m_Length += m_Length

		    if (m_Length < _CurrentIndex)
		        m_Length += m_Length
		    endif
            
		    throw new System.MissingMethodException()
		    ulong local32 = 0

		    ..ctor()
		    this._AttachParentPrioritization = local32
		endif
        
		Unity.Collections.NativeArray`1<ProjectM.Network.PrioritizeSystem/AttachParentPrioritization> _AttachParentPrioritization = this._AttachParentPrioritization

		SLSNativeArrayExtensions.Clear<ProjectM.Network.PrioritizeSystem/AttachParentPrioritization>(_AttachParentPrioritization) //(NativeArray`1 source)
		ProjectM.Network.UserActivityGridSystem _UserActivityGridSystem = this._UserActivityGridSystem

		ProjectM.Network.UserActivityGrid userActivityGrid = .GetUserActivityGrid()
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> inputDataEntityNetworkIdFromUserIndex = userActivityGrid.InputDataEntityNetworkIdFromUserIndex
		ulong local47 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Collections.NativeQueue`1/ParallelWriter<T> parallelWriter = .AsParallelWriter()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkId> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.NetworkId>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkedSettings> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Network.NetworkedSettings>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.Network.UpToDateUserBitMask>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OnlySyncToUserBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Network.OnlySyncToUserBuffer>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.PrefabGUID> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.PrefabGUID>()

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		ProjectM.Network.UserBitMask128 userBitMask128 = .CalculateAllUserBitMask()
		Unity.Entities.EntityQuery _AlwaysNetworkEntityQuery = this._AlwaysNetworkEntityQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency
		dependency2. = constant79
		dependency2. = inputDataEntityNetworkIdFromUserIndex
		dependency2. = constant79
		dependency2. = inputDataEntityNetworkIdFromUserIndex
		dependency2. = constant79
		dependency2. = inputDataEntityNetworkIdFromUserIndex
		dependency2. = constant79
		dependency2. = inputDataEntityNetworkIdFromUserIndex

		if (_UserActivityGridSystem != 0)
            goto INSN_1848208E0
        endif
		dependency2.jobGroup = constant79
		dependency2. = inputDataEntityNetworkIdFromUserIndex

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobEntityBatchExtensions.Schedule<ProjectM.Network.PrioritizeSystem/AddAlwaysSyncToUsersJob>()

		base.set_Dependency()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle5 = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkId> componentTypeHandle6 = .GetComponentTypeHandle<ProjectM.Network.NetworkId>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkedSettings> componentTypeHandle7 = .GetComponentTypeHandle<ProjectM.Network.NetworkedSettings>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> componentTypeHandle8 = .GetComponentTypeHandle<ProjectM.Network.UpToDateUserBitMask>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.AttachParentId> componentTypeHandle9 = .GetComponentTypeHandle<ProjectM.AttachParentId>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OnlySyncToUserBuffer> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Network.OnlySyncToUserBuffer>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.PrefabGUID> componentTypeHandle10 = .GetComponentTypeHandle<ProjectM.PrefabGUID>()

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = base.GetEntityTypeHandle()
		Unity.Entities.EntityQuery _CloseToUserQuery = this._CloseToUserQuery

		Unity.Jobs.JobHandle dependency3 = .Dependency
		dependency3. = constant108
		dependency3. = inputDataEntityNetworkIdFromUserIndex
		dependency3. = constant108
		dependency3. = inputDataEntityNetworkIdFromUserIndex
		dependency3. = constant108
		dependency3. = inputDataEntityNetworkIdFromUserIndex
		dependency3. = constant108
		dependency3. = inputDataEntityNetworkIdFromUserIndex

		if (_UserActivityGridSystem != 0)
            goto INSN_184820B50
        endif
		dependency3.jobGroup = constant108
		dependency3. = inputDataEntityNetworkIdFromUserIndex
		dependency3. = constant108
		dependency3. = inputDataEntityNetworkIdFromUserIndex

		Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Network.PrioritizeSystem/AddCloseToUserJob>()

		base.set_Dependency()
		ulong local100 = 0
		ulong local101 = 0

		.SetSharedComponentFilter<ProjectM.AttachedDepth>(local100) //(SharedComponent1 sharedComponent1)

		System.Int32 int32 = .CalculateChunkCount()

		if (int32 <= 0)
            goto INSN_184820EB2
        endif

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Attached> componentTypeHandle11 = .GetComponentTypeHandle<ProjectM.Attached>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkId> componentTypeHandle12 = .GetComponentTypeHandle<ProjectM.Network.NetworkId>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> componentTypeHandle13 = .GetComponentTypeHandle<ProjectM.Network.UpToDateUserBitMask>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.AttachParentId> componentTypeHandle14 = .GetComponentTypeHandle<ProjectM.AttachParentId>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OnlySyncToUserBuffer> bufferTypeHandle3 = .GetBufferTypeHandle<ProjectM.Network.OnlySyncToUserBuffer>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.PrefabGUID> componentTypeHandle15 = .GetComponentTypeHandle<ProjectM.PrefabGUID>()

		Unity.Entities.EntityTypeHandle entityTypeHandle3 = base.GetEntityTypeHandle()
		Unity.Entities.EntityQuery _AttachedQuery = this._AttachedQuery

		Unity.Jobs.JobHandle dependency4 = base.Dependency
		  = dependency4.
		this.<>ClearUserBufferJob_entityQuery = constant134
		  = dependency4.
		this.<>ClearUserBufferJob_entityQuery = inputDataEntityNetworkIdFromUserIndex
		  = dependency4.
		this.<>ClearUserBufferJob_entityQuery = constant134
		  = dependency4.
		this.<>ClearUserBufferJob_entityQuery = inputDataEntityNetworkIdFromUserIndex
		  = dependency4.
		this.<>ClearUserBufferJob_entityQuery = constant134
		  = dependency4.
		this.<>ClearUserBufferJob_entityQuery = inputDataEntityNetworkIdFromUserIndex
		  = dependency4.
		this.<>ClearUserBufferJob_entityQuery = constant134
		this.<>ClearUserBufferJob_entityQuery = inputDataEntityNetworkIdFromUserIndex

		if (int32 != 0)
            goto INSN_184820DE2
        endif
		  = dependency4.
		this.<>ClearUserBufferJob_entityQuery = constant135
		  = dependency4.
		  = dependency4.
		this.<>ClearUserBufferJob_entityQuery = inputDataEntityNetworkIdFromUserIndex
		this.<>ClearUserBufferJob_entityQuery = constant135
		this.<>ClearUserBufferJob_entityQuery = dependency4

		Unity.Jobs.JobHandle jobHandle4 = Unity.Entities.JobEntityBatchExtensions.Schedule<ProjectM.Network.PrioritizeSystem/AddAttachedJob>()

		base.set_Dependency()
		local101 += 1

		.SetSharedComponentFilter<ProjectM.AttachedDepth>(local101) //(SharedComponent1 sharedComponent1)

		System.Int32 int322 = .CalculateChunkCount()

		INSN_184820EB2:

		.ResetFilter()
		ulong local132 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local133 = 0
		ulong local134 = 0
		System.Int32 constant150 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("MoveToList", {'constant150' (constant value of type System.UInt16)}, local133, local134) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local136 = 0
		ulong local137 = 0
		System.Int32 constant152 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Sort", {'constant152' (constant value of type System.UInt16)}, local136, local137) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		ulong local141 = 0

		Unity.Jobs.JobHandle dependency5 = .Dependency

		.ScheduleTimeInitialize(this, local141) //(PrioritizeSystem componentSystem, <>c__DisplayClass13_0& displayClass)

		Unity.Jobs.JobHandle jobHandle5 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_BuildAndSortPriorityList>()

		base.set_Dependency()

		Unity.Core.TimeData time = base.Time

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.UserEntityNetworkState> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.UserEntityNetworkState>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.PriorityEntitiesToSerializeBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Network.PriorityEntitiesToSerializeBuffer>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.PanicEntitiesToSerializeBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Network.PanicEntitiesToSerializeBuffer>()
		  = bufferFromEntity3.

		Unity.Jobs.JobHandle dependency6 = .Dependency
		  = dependency6.
		  = dependency6.
		  = dependency6.
		  = dependency6.
		  = dependency6.
		  = dependency6.
		  = dependency6.
		  = dependency6.
		  = dependency6.

		Unity.Jobs.JobHandle jobHandle6 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Network.PrioritizeSystem/AddEntitiesToUsersJob>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency7 = .Dependency

		Unity.Jobs.JobHandle jobHandle7 = .Dispose()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency8 = .Dependency

		Unity.Jobs.JobHandle jobHandle8 = .Dispose()

		base.set_Dependency()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities3 = base.Entities

		Unity.Jobs.JobHandle dependency9 = .Dependency

		.ScheduleTimeInitialize(this) //(PrioritizeSystem componentSystem)
		Unity.Entities.EntityQuery <>SortEntitiesToSerialize_entityQuery = this.<>SortEntitiesToSerialize_entityQuery

		Unity.Jobs.JobHandle jobHandle9 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_SortEntitiesToSerialize>()

		base.set_Dependency()

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LogPrioritization>()

		if (boolean == False)
            goto INSN_1848212C4
        endif

		this.LogDebugging()

		INSN_1848212C4:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	System.Void LogDebugging()
		ulong local2 = 0
		ulong local3 = 0
		ulong local5 = 0
		ulong local6 = 0

		Unity.Jobs.JobHandle dependency = .Dependency

		.Complete()
		ulong local11 = 0

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()
		ulong local19 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize(this, local19) //(PrioritizeSystem componentSystem, <>c__DisplayClass14_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>GetDebugInfo_entityQuery = this.<>GetDebugInfo_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>GetDebugInfo_profilerMarker = this.<>GetDebugInfo_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo>()
		ulong local31 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant49 == 0)

		    if (local30 != 0)
		        System.UInt32 local34 = local30 - 1
		    endif
            

		    .WriteToDisplayClass(local19) //(<>c__DisplayClass14_0& displayClass)
		    System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		    stringBuilder..ctor()

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("PrioritizeSystem.LogDebugging()") //(String value)
		    System.Object[] local40 = new System.Object[7]

		    if (local40 == 0)
                goto INSN_18481EF25
            endif

		    if (local40 == 0)
                goto INSN_18481F4B2
            endif

		    INSN_18481EF25:
		    local40[0] = local40

		    if (local42 == 0)
                goto INSN_18481EF80
            endif

		    if (local42 == 0)
                goto INSN_18481F4D2
            endif

		    INSN_18481EF80:
		    local40[1] = local42

		    if (constant76 == 0)
                goto INSN_18481EFDB
            endif

		    if (constant76 == 0)
                goto INSN_18481F4F2
            endif

		    INSN_18481EFDB:
		    local40[2] = constant76

		    if (constant84 == 0)
                goto INSN_18481F030
            endif

		    if (constant84 == 0)
                goto INSN_18481F512
            endif

		    INSN_18481F030:
		    local40[3] = constant84

		    if (constant92 == 0)
                goto INSN_18481F085
            endif

		    if (constant92 == 0)
                goto INSN_18481F532
            endif

		    INSN_18481F085:
		    local40[4] = constant92

		    if (constant100 == 0)
                goto INSN_18481F0DA
            endif

		    if (constant100 == 0)
                goto INSN_18481F552
            endif

		    INSN_18481F0DA:
		    local40[5] = constant100

		    if (local47 == 0)
                goto INSN_18481F12F
            endif

		    if (local47 == 0)
                goto INSN_18481F572
            endif

		    INSN_18481F12F:
		    local40[6] = local47

		    System.String string = System.String.Format("Total: {0} Latest state: {1}/{2} alwaysNetworked latest state: {3}/{4} attached latest state: {5}/{6}", local40) //(String format, Object[] args)

		    System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string) //(String value)

		    System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine()

		    System.Int32 int32 = stringBuilder.CalculateEntityCount()

		    System.String string2 = System.String.Format("Attached: {0}", int32) //(String format, Object arg0)

		    System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string2) //(String value)
		    ulong local60 = 0

		    stringBuilder.SetSharedComponentFilter<ProjectM.AttachedDepth>(local60) //(SharedComponent1 sharedComponent1)

		    System.Int32 int322 = stringBuilder.CalculateChunkCount()

		    if (int322 <= 0)
                goto INSN_18481F25E
            endif

		    System.Int32 int323 = .CalculateEntityCount()

		    System.String string3 = System.String.Format("  Depth: {0} Entities: {1}", local63, int323) //(String format, Object arg0, Object arg1)

		    System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string3) //(String value)
		    local31 += 1

		    stringBuilder.SetSharedComponentFilter<ProjectM.AttachedDepth>(local31) //(SharedComponent1 sharedComponent1)

		    System.Int32 int324 = stringBuilder.CalculateChunkCount()

		    INSN_18481F25E:

		    stringBuilder.ResetFilter()

		    System.Boolean isCreated = .IsCreated

		    if (isCreated == False)
                goto INSN_18481F43F
            endif

		    System.Int32 length = .Length

		    System.String string4 = System.String.Format("EntitiesToSerializeBuffer. Lenght: {0}", length) //(String format, Object arg0)

		    System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string4) //(String value)

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_18481F400
            endif

		    T current = .Current
		      = .

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 == False)
                goto INSN_18481F300
            endif

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, local3) //(EntityManager entityManager, Entity entity)

		    System.String string5 = System.String.Format("{0} priority: {1} depth: {2}", debugName, debugName, local91) //(String format, Object arg0, Object arg1, Object arg2)

		    System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine(string5) //(String value)

		    INSN_18481F400:

		    .Dispose()

		    if (local90 != 0)
                goto INSN_18481F598
            endif

		    INSN_18481F43F:

		    System.String string6 = stringBuilder.ToString()

		    UnityEngine.Debug.Log(string6) //(Object message)
		    return
		    throw new System.NullReferenceException()
		endif
        

		INSN_18481F4B2:

		INSN_18481F4D2:

		INSN_18481F4F2:

		INSN_18481F512:

		INSN_18481F532:

		INSN_18481F552:

		INSN_18481F572:

		INSN_18481F598:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	static System.Boolean Contains(Unity.Entities.DynamicBuffer`1<ProjectM.Network.OnlySyncToUserBuffer> list, Unity.Entities.Entity entity)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<Unity.Entities.Entity> dynamicBuffer = .Reinterpret<Unity.Entities.Entity>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	static System.Single GetPriority(ProjectM.Network.UserActivityGrid& userActivityGrid, System.Int32 userIndex, ProjectM.Network.NetworkId rootEntityNetworkId, System.Single basePriority)
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> controlledEntityNetworkIdFromUserIndex = userActivityGrid.ControlledEntityNetworkIdFromUserIndex

		[instruction error - managed method being called is null]

		if (NetworkId == 0)
		    Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> userEntityNetworkIdFromUserIndex = userActivityGrid.UserEntityNetworkIdFromUserIndex

		    [instruction error - managed method being called is null]

		    if (NetworkId == 0)
		        Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> inputDataEntityNetworkIdFromUserIndex = userActivityGrid.InputDataEntityNetworkIdFromUserIndex

		        [instruction error - managed method being called is null]

		        if (NetworkId == 0)
                    goto INSN_18481EAB4
                endif
		    endif
            

		    INSN_18481EAB4:
		    return basePriority



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	static System.Single GetPriorityWithPosition(ProjectM.Network.UserActivityGrid& userActivityGrid, System.Int32 userIndex, ProjectM.Network.NetworkId rootEntityNetworkId, System.Single basePriority, Unity.Mathematics.float2 position)
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> controlledEntityNetworkIdFromUserIndex = userActivityGrid.ControlledEntityNetworkIdFromUserIndex

		[instruction error - managed method being called is null]

		if (NetworkId == 0)
		    Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> userEntityNetworkIdFromUserIndex = userActivityGrid.UserEntityNetworkIdFromUserIndex

		    [instruction error - managed method being called is null]

		    if (NetworkId == 0)
		        Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> inputDataEntityNetworkIdFromUserIndex = userActivityGrid.InputDataEntityNetworkIdFromUserIndex

		        [instruction error - managed method being called is null]

		        if (NetworkId == 0)
                    goto INSN_18481E964
                endif
		    endif
            

		    INSN_18481E964:
		    return basePriority



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	static System.Void LogNetworkIdError(Unity.Entities.ArchetypeChunk chunk, System.Int32 entityIndex, Unity.Entities.EntityTypeHandle entityType, Unity.Entities.ComponentTypeHandle`1<ProjectM.PrefabGUID> prefabGuidType, ProjectM.Network.NetworkId networkId)
		System.Int32 local5 = entityType.m_Length

		System.Boolean boolean = chunk.Has<ProjectM.PrefabGUID>()

		if (boolean != False)

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> nativeArray2 = .GetNativeArray<ProjectM.PrefabGUID>()
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Object[] local12 = new System.Object[5]

		    if (local12 != 0)

		        if (local12 == 0)
                    goto INSN_18481F8B6
                endif
		    endif
            
		    local12[0] = local12

		    if (local12 == 0)
                goto INSN_18481F74F
            endif

		    if (local12 == 0)
                goto INSN_18481F8D6
            endif

		    INSN_18481F74F:
		    local12[1] = local12

		    if (local12 == 0)
                goto INSN_18481F79D
            endif

		    if (local12 == 0)
                goto INSN_18481F8F6
            endif

		    INSN_18481F79D:
		    local12[2] = local12

		    if (local12 == 0)
                goto INSN_18481F7F3
            endif

		    if (local12 == 0)
                goto INSN_18481F916
            endif

		    INSN_18481F7F3:
		    local12[3] = local12

		    if (local12 == 0)
                goto INSN_18481F845
            endif

		    if (local12 == 0)
                goto INSN_18481F936
            endif

		    INSN_18481F845:
		    local12[4] = local12

		    System.String string = System.String.Format("Entity ({0}, {1}) PrefabGuid: {2} has an networkId error. NetworkId: {3}:{4}", local12) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18481F8B6:

		INSN_18481F8D6:

		INSN_18481F8F6:

		INSN_18481F916:

		INSN_18481F936:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.PriorityEntitiesToSerializeBuffer>()
		local5[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.PanicEntitiesToSerializeBuffer>()
		local5[2] = componentType3
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>ClearUserBufferJob_entityQuery = constant36
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local10[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local13[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.PriorityEntitiesToSerializeBuffer>()
		local13[1] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.PanicEntitiesToSerializeBuffer>()
		local13[2] = componentType6
		entityQueryDesc2.All = local13

		[instruction error - managed method being called is null]
		this.<>SortEntitiesToSerialize_entityQuery = constant62

		Unity.Entities.EntityQuery entityQuery = ProjectM.Network.PrioritizeSystem.<>GetEntityQuery_ForGetDebugInfo_From()
		this.<>GetDebugInfo_entityQuery = constant63
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local22 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local22, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local23 = 0
		ulong local24 = 0
		System.Int32 constant69 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetDebugInfo", {'constant69' (constant value of type System.UInt16)}, local23, local24) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetDebugInfo_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForClearUserBufferJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.PriorityEntitiesToSerializeBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.PanicEntitiesToSerializeBuffer>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSortEntitiesToSerialize_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.PriorityEntitiesToSerializeBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.PanicEntitiesToSerializeBuffer>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetDebugInfo_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.PriorityEntitiesToSerializeBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UserEntityNetworkState>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ConnectedUser>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()


