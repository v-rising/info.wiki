Type: SetupNetworkIdSystem_OnPersistenceLoad


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Network.SetupNetworkIdSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Network.SetupNetworkIdSystem>()
		this._SetupNetworkIdSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 80 = 80
		ulong local3 = 0
		ulong local4 = 0
		ulong local7 = 0
		ulong local8 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem2 = this._NetworkIdSystem

		_NetworkIdSystem2.ResetDependency()

		System.Int32 int32 = .Count()

		if (int32 == 0)

		    base.CompleteDependency()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local20 = 0

		    .ScheduleTimeInitialize(this, local3) //(SetupNetworkIdSystem_OnPersistenceLoad componentSystem, <>c__DisplayClass4_0& displayClass)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local24 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(local20, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    System.Int64 local30 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local20) //(IntPtr markerPtr)

		    if (<>OnUpdate_LambdaJob0_entityQuery != 0)
                goto INSN_18213543D
            endif

		    if (local30 == 0)
                goto INSN_182134FFA
            endif
		    System.UInt32 local33 = local30 - 1

		    INSN_182134FFA:

		    [instruction error - managed method being called is null]
		     += 48

		    System.Int32 length = .Length
		     += 48

		    System.Int32 length2 = .Length
		      = length2.
		      = length2.

		    ProjectM.Network.SetupNetworkIds.GrowIdGenerations()
		     += 64

		    System.Int32 count = .Count
		    ulong local42 = 0
		    System.Int32 3 = 3

		    ..ctor(count, 3) //(Int32 capacity, Allocator allocator)
		     += 64

		    System.Boolean boolean = .TryDequeue(local3) //(T& item)

		    if (boolean != False)
                goto INSN_1821353CB
            endif

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local49 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_18213518F
            endif
		     += 8

		    INSN_18213518F:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		    local33 += 1
		    ulong local54 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (<>OnUpdate_LambdaJob0_entityQuery != 0)
                goto INSN_182135448
            endif

		    if (local33 == 0)
                goto INSN_18213521C
            endif
		    System.UInt32 local56 = local33 - 1
		    local33 = local56
		    if ( == 604) local33 = local56

		    INSN_18213521C:

		    .WriteToDisplayClass(local3) //(<>c__DisplayClass4_0& displayClass)

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray(local42) //(Allocator allocator)

		    while (local54 < )
		         += 64

		        .Enqueue(local54) //(T value)
		        local54 += 1
		    endwhile
            

		    .Dispose()

		    Unity.Entities.EntityTypeHandle entityTypeHandle = .GetEntityTypeHandle()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkId> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.NetworkId>()
		      = componentTypeHandle.
		      = componentTypeHandle.

		    Unity.Entities.JobChunkExtensions.Run<ProjectM.Network.SetupNetworkIds>()
		     += 48

		    System.Int32 length3 = .Length

		    if (length == length3)
                goto INSN_18213539D
            endif

		    .GrowUserEntityNetworkState(length) //(Int32 oldCount)

		    INSN_18213539D:
		    throw new System.MissingMethodException()

		    if (<>OnUpdate_LambdaJob0_entityQuery != 0)
                goto INSN_18213546F
            endif

		    INSN_1821353CB:

		    System.Boolean boolean2 = .Add(local3) //(T item)
		endif
        

		UnityEngine.Debug.LogError("When loading, something already existed in the NetworkIdToEntityMap! This should be empty so we can register all loaded entities into it.") //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_18213543D:

		INSN_182135448:

		INSN_18213546F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local7[1] = componentType2
		entityQueryDesc.All = local7
		entityQueryDesc.Options = 18

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant42 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant42' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 2
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local25[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local25[1] = componentType4
		entityQueryDesc2.All = local25
		entityQueryDesc2.Options = 18

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant64
		this._MainQuery = constant65
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant75 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant75' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 18

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 18

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002BAB$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00002BB4$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


