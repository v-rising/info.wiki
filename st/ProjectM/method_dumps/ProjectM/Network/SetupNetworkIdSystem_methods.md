Type: SetupNetworkIdSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	System.Int32 get_NumOfFreeIds()

		System.Int32 count = .Count
		return count



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	System.Int32 get_MaxIds()

		System.Int32 length = .Length
		return length



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem
		Unity.Entities.EntityQueryDesc[] local4 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.NetworkId>()
		local5[1] = componentType2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc()

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1848DAC63
            endif
		endif
        
		local4[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		ulong local11 = 0
		this._SetupNetworkIdQuery = constant33
		System.Int32 4 = 4

		..ctor(0x40000, 4) //(Int32 initialCapacity, Allocator allocator)
		this.IdGenerations = local11

		.ResizeUninitialized(0x40000) //(Int32 length)
		ulong local12 = 0
		ulong local13 = 0

		.set_Item(local13, local12) //(Int32 index, T value)

		System.Int32 length = .Length

		if (length <= 1)
            goto INSN_1848DABAC
        endif

		.set_Item()
		 += 1

		System.Int32 length2 = .Length

		INSN_1848DABAC:
		ulong local16 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this.FreeIds = local16

		System.Int32 length3 = .Length

		if (length3 <= 1)
            goto INSN_1848DAC28
        endif

		.Enqueue()
		 += 1

		System.Int32 length4 = .Length

		INSN_1848DAC28:
		return
		throw new System.NullReferenceException()

		INSN_1848DAC63:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	static System.Void ReturnNetworkId(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity targetEntity, ProjectM.Network.NetworkId networkId, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMap, Unity.Collections.NativeArray`1<System.Byte> idGenerations, Unity.Collections.NativeQueue`1<System.Int32> freeIds, System.Boolean forceRemoveEvenIfNotMatchingEntity)

		System.Boolean boolean = networkIdMap.TryGetValue()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean == False)
                goto INSN_1848DC9C9
            endif

		    System.Boolean boolean2 = targetEntity.HasComponent<ProjectM.PrefabGUID>(targetEntity) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.PrefabGUID componentData = targetEntity.GetComponentData<ProjectM.PrefabGUID>(targetEntity) //(Entity entity)
		    else
		        ulong local11 = 0

		        [instruction error - managed method being called is null]
		    endif
            

		    System.Boolean boolean3 = local11.HasComponent<ProjectM.PrefabGUID>(targetEntity) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1848DC49A
            endif

		    ProjectM.PrefabGUID componentData2 = local11.GetComponentData<ProjectM.PrefabGUID>(targetEntity) //(Entity entity)

		    INSN_1848DC49A:
		    ulong local14 = 0

		    [instruction error - managed method being called is null]
		    System.Int32 local15 = componentData2.GuidHash
		    System.Int64 local16 = 8
		    System.Object[] local17 = new System.Object[8]

		    if (local18 == 0)
                goto INSN_1848DC4F4
            endif

		    if (local18 == 0)
                goto INSN_1848DCA19
            endif

		    INSN_1848DC4F4:
		    local17[0] = local18

		    if (local19 == constant32)
                goto INSN_1848DC548
            endif

		    if (local19 == constant34)
                goto INSN_1848DCA39
            endif

		    INSN_1848DC548:
		    local17[1] = local19

		    if (local20 == 0)
                goto INSN_1848DC595
            endif

		    if (local20 == 0)
                goto INSN_1848DCA59
            endif

		    INSN_1848DC595:
		    local17[2] = local20

		    if (local21 == 0)
                goto INSN_1848DC5E6
            endif

		    if (local21 == 0)
                goto INSN_1848DCA79
            endif

		    INSN_1848DC5E6:
		    local17[3] = local21

		    if (local22 == 0)
                goto INSN_1848DC633
            endif

		    if (local22 == 0)
                goto INSN_1848DCA99
            endif

		    INSN_1848DC633:
		    local17[4] = local22

		    if (local23 == 0)
                goto INSN_1848DC683
            endif

		    if (local23 == 0)
                goto INSN_1848DCAB9
            endif

		    INSN_1848DC683:
		    local17[5] = local23

		    if (local24 == 0)
                goto INSN_1848DC6D8
            endif

		    if (local24 == 0)
                goto INSN_1848DCAD9
            endif

		    INSN_1848DC6D8:
		    local17[6] = local24

		    if (local25 == 0)
                goto INSN_1848DC725
            endif

		    if (local25 == 0)
                goto INSN_1848DCAF9
            endif

		    INSN_1848DC725:
		    local17[7] = local25

		    System.String string = System.String.Format("Tried to return a networkId: {0}:{1} for an entity that was not the owner of that NetworkId. Target Entity: {2}:{3}, Target PrefabGuid: {4}, Actual NetworkId Owner: {5}:{6}, Actual Owner PrefabGuid: {7}.", local17) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    if ( != 0)
                goto INSN_1848DC9C9
            endif
		    return
		endif
        

		System.Boolean boolean4 = networkIdMap.HasComponent<ProjectM.PrefabGUID>(targetEntity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_1848DC7D4
        endif

		ProjectM.PrefabGUID componentData3 = networkIdMap.GetComponentData<ProjectM.PrefabGUID>(targetEntity) //(Entity entity)

		INSN_1848DC7D4:
		ulong local31 = 0

		[instruction error - managed method being called is null]
		System.Int32 local32 = componentData3.GuidHash
		System.Int64 local33 = 5
		System.Object[] local34 = new System.Object[5]

		if (local35 == 0)
            goto INSN_1848DC82E
        endif

		if (local35 == 0)
            goto INSN_1848DCB1F
        endif

		INSN_1848DC82E:
		local34[0] = local35

		if (local36 == constant96)
            goto INSN_1848DC881
        endif

		if (local36 == constant98)
            goto INSN_1848DCB3F
        endif

		INSN_1848DC881:
		local34[1] = local36

		if (local37 == 0)
            goto INSN_1848DC8CD
        endif

		if (local37 == 0)
            goto INSN_1848DCB5F
        endif

		INSN_1848DC8CD:
		local34[2] = local37

		if (local38 == 0)
            goto INSN_1848DC91D
        endif

		if (local38 == 0)
            goto INSN_1848DCB7F
        endif

		INSN_1848DC91D:
		local34[3] = local38

		if (local39 == 0)
            goto INSN_1848DC969
        endif

		if (local39 == 0)
            goto INSN_1848DCB9F
        endif

		INSN_1848DC969:
		local34[4] = local39

		System.String string2 = System.String.Format("Tried to return a networkId: {0}:{1} that didn't exist in the networkIdMap. Target Entity: {2}:{3}, Target PrefabGuid: {4}", local34) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)

		if ( == 0)
            goto INSN_1848DC786
        endif

		INSN_1848DC9C9:
		System.Int32 local43 = networkId.Index
		System.Int32 local44 = networkId.Index
		 += 1
		System.Int64 local45 = 1
		local44.m_value = local45

		local45.Enqueue(local43) //(T value)

		System.Boolean boolean5 = networkIdMap.Remove(networkId) //(TKey key)
		throw new System.NullReferenceException()

		INSN_1848DCA19:

		INSN_1848DCA39:

		INSN_1848DCA59:

		INSN_1848DCA79:

		INSN_1848DCA99:

		INSN_1848DCAB9:

		INSN_1848DCAD9:

		INSN_1848DCAF9:

		INSN_1848DCB1F:

		INSN_1848DCB3F:

		INSN_1848DCB5F:

		INSN_1848DCB7F:

		INSN_1848DCB9F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	System.Void OnUpdate()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem
		ulong local2 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem2 = this._NetworkIdSystem

		_NetworkIdSystem2.ResetDependency()

		base.CompleteDependency()

		System.Int32 length = .Length

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkId> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.NetworkId>()
		Unity.Collections.NativeList`1<System.Byte> idGenerations = this.IdGenerations
		Unity.Collections.NativeQueue`1<System.Int32> freeIds = this.FreeIds
		Unity.Entities.EntityQuery _SetupNetworkIdQuery = this._SetupNetworkIdQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.Network.SetupNetworkIds>()

		System.Int32 length2 = .Length

		if (length != length2)

		    this.GrowUserEntityNetworkState(length) //(Int32 oldCount)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	System.Void GrowUserEntityNetworkState(System.Int32 oldCount)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Int32 length = .Length

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>GrowUserEntityNetworkState_LambdaJob0_entityQuery = this.<>GrowUserEntityNetworkState_LambdaJob0_entityQuery
		ulong local11 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>GrowUserEntityNetworkState_LambdaJob0_profilerMarker = this.<>GrowUserEntityNetworkState_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0>(local7, <>GrowUserEntityNetworkState_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (<>GrowUserEntityNetworkState_LambdaJob0_entityQuery != 0)
            goto INSN_1848DA6C4
        endif

		[instruction error - managed method being called is null]
		return

		INSN_1848DA6C4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UserEntityNetworkState>()
		local7[0] = componentType
		entityQueryDesc.All = local7
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		this.<>GrowUserEntityNetworkState_LambdaJob0_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.SetupNetworkIdSystem/ProjectM.Network.<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GrowUserEntityNetworkState_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GrowUserEntityNetworkState_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGrowUserEntityNetworkState_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UserEntityNetworkState>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem
	static System.Void Initialize$<>c__DisplayClass_GrowUserEntityNetworkState_LambdaJob0_RunWithoutJobSystem_00002BCA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


