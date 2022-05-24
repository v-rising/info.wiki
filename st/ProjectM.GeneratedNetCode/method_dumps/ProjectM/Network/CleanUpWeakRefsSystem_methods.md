Type: CleanUpWeakRefsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.ReceivePacketSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Network.ReceivePacketSystem>()
		this._ReceivePacketSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem
	System.Void OnUpdate()
		System.Int32 104 = 104
		ulong local4 = 0
		ProjectM.Network.ReceivePacketSystem _ReceivePacketSystem = this._ReceivePacketSystem

		_ReceivePacketSystem.ResetDependency()
		ProjectM.Network.ReceivePacketSystem _ReceivePacketSystem2 = this._ReceivePacketSystem
		ProjectM.Network.WeakRefTracker _WeakRefTracker = _ReceivePacketSystem2._WeakRefTracker
		Unity.Collections.NativeMultiHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.WeakRefTracker/WeakRefId> references_ToNetworkId_FromWeakRef = _ReceivePacketSystem2._WeakRefTracker.References_ToNetworkId_FromWeakRef
		Unity.Collections.NativeQueue`1<ProjectM.Network.WeakRefTracker/NewEntityEntry> newEntities = _ReceivePacketSystem2._WeakRefTracker.NewEntities

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CleanUpWeakRefs_entityQuery = this.<>CleanUpWeakRefs_entityQuery
		ulong local17 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CleanUpWeakRefs_profilerMarker = this.<>CleanUpWeakRefs_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant20 != 0)
            goto INSN_1812F036C
        endif

		.WriteToDisplayClass()
		return
		throw new System.NullReferenceException()

		INSN_1812F036C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Network.CleanUpWeakRefsSystem.<>GetEntityQuery_ForCleanUpWeakRefs_From()
		this.<>CleanUpWeakRefs_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CleanUpWeakRefs", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CleanUpWeakRefs_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCleanUpWeakRefs_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkSnapshot>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem
	static System.Void Initialize$<>c__DisplayClass_CleanUpWeakRefs_RunWithoutJobSystem_0000017D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


