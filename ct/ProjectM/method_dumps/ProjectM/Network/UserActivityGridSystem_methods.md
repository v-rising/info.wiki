Type: UserActivityGridSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	System.Void OnCreate()
		ulong local1 = 0
		this._CellCountAxis = 200
		System.Int32 1 = 1
		System.Int32 4 = 4
		this._CellCount = 200

		[instruction error - managed method being called is null]
		System.Int32 _CellCount = this._CellCount
		this._UserActivityGrid = 

		..ctor(_CellCount, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._UserBitMaskGrid = 

		..ctor(128, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._UserEntities = 

		..ctor(128, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._UserEntitiesNetworkId = 

		..ctor(128, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._UserControlled = 

		..ctor(128, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._UserInputDataNetworkId = 

		..ctor(128, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._UserPositions = 

		..ctor(128, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this._UserControlledEntities = 
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._Cells = 

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)
		this._IsServerWorld = isServerWorld
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	System.Void OnDestroy()

		[instruction error - managed method being called is null]
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	ProjectM.Network.UserActivityGrid GetUserActivityGrid()
		. = 3309830144
		. = 3309830144
		. = 32
		this. = constant1
		this.m_StatePtr = 
		this. = 
		this._UserBitMaskGrid.m_Length = 
		this._UserEntities.m_Length = 
		this._UserEntitiesNetworkId.m_Length = 
		this._UserControlled.m_Length = 
		this._UserControlledEntities.m_Length = 
		this._UserInputDataNetworkId.m_Length = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	System.Void OnUpdate()
		ulong local6 = 0

		[instruction error - managed method being called is null]
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> _UserBitMaskGrid = this._UserBitMaskGrid

		SLSNativeArrayExtensions.Clear<ProjectM.Network.UserBitMask128>(_UserBitMaskGrid) //(NativeArray`1 source)
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> _UserEntities = this._UserEntities

		SLSNativeArrayExtensions.Clear<Unity.Entities.Entity>(_UserEntities) //(NativeArray`1 source)
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> _UserPositions = this._UserPositions

		SLSNativeArrayExtensions.Clear<Unity.Mathematics.float2>(_UserPositions) //(NativeArray`1 source)
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> _UserEntitiesNetworkId = this._UserEntitiesNetworkId

		SLSNativeArrayExtensions.Clear<ProjectM.Network.NetworkId>(_UserEntitiesNetworkId) //(NativeArray`1 source)
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> _UserControlled = this._UserControlled

		SLSNativeArrayExtensions.Clear<ProjectM.Network.NetworkId>(_UserControlled) //(NativeArray`1 source)
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> _UserInputDataNetworkId = this._UserInputDataNetworkId

		SLSNativeArrayExtensions.Clear<ProjectM.Network.NetworkId>(_UserInputDataNetworkId) //(NativeArray`1 source)
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> _UserControlledEntities = this._UserControlledEntities

		SLSNativeArrayExtensions.Clear<Unity.Entities.Entity>(_UserControlledEntities) //(NativeArray`1 source)
		Unity.Collections.NativeBitArray _UserActivityGrid = this._UserActivityGrid
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> _UserBitMaskGrid2 = this._UserBitMaskGrid
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> _UserEntities2 = this._UserEntities
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> _UserEntitiesNetworkId2 = this._UserEntitiesNetworkId
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> _UserControlledEntities2 = this._UserControlledEntities
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> _UserControlled2 = this._UserControlled
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> _UserInputDataNetworkId2 = this._UserInputDataNetworkId
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> _UserPositions2 = this._UserPositions
		System.Int32 _CellCountAxis = this._CellCountAxis
		Unity.Collections.NativeList`1<System.Int32> _Cells = this._Cells

		if (this._IsServerWorld == local6)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery
		    ulong local37 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob1_profilerMarker = this.<>OnUpdate_LambdaJob1_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant40 != 0)
                goto INSN_1826D8560
            endif

		    [instruction error - managed method being called is null]
		else

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local50 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant54 != 0)
                goto INSN_1826D856B
            endif

		    [instruction error - managed method being called is null]
		endif
        
		return

		INSN_1826D8560:

		INSN_1826D856B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	System.Void DrawDebugData()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		Unity.Collections.NativeBitArray _UserActivityGrid = this._UserActivityGrid
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> _UserBitMaskGrid = this._UserBitMaskGrid
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> _UserEntities = this._UserEntities
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> _UserEntitiesNetworkId = this._UserEntitiesNetworkId
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> _UserControlledEntities = this._UserControlledEntities
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> _UserControlled = this._UserControlled
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> _UserInputDataNetworkId = this._UserInputDataNetworkId
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> _UserPositions = this._UserPositions
		System.Int32 _CellCountAxis = this._CellCountAxis

		if (this._IsServerWorld != local2)
		    ulong local16 = 0
		    ulong local17 = 0

		    ..ctor(local17, 0.5, 1) //(Single r, Single g, Single b)
		else

		    UnityEngine.Color yellow = UnityEngine.Color.yellow
		endif
        

		[instruction error - managed method being called is null]

		if (yellow <= 0)
            goto INSN_1826D77A6
        endif

		[instruction error - managed method being called is null]

		if (yellow == 0)
            goto INSN_1826D778B
        endif

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		UnityEngine.Debug.DrawLine()

		INSN_1826D778B:
		local2 += 1

		[instruction error - managed method being called is null]

		INSN_1826D77A6:

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local39 = 0

		.ScheduleTimeInitialize(this) //(UserActivityGridSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>DrawDebugData_LambdaJob0_entityQuery = this.<>DrawDebugData_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>DrawDebugData_LambdaJob0_profilerMarker = this.<>DrawDebugData_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0>(local39, <>DrawDebugData_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local39) //(IntPtr markerPtr)

		if (constant42 != 0)
            goto INSN_1826D7888
        endif
		return

		INSN_1826D7888:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Network.UserActivityGridSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant14
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant24 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant24' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Network.UserActivityGridSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local17 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local17, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant36' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local24 = 1
		Unity.Entities.EntityQueryDesc[] local25 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local25[0] = entityQueryDesc
		System.Int64 local28 = 2
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local29[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local29[1] = componentType2
		entityQueryDesc.All = local29

		[instruction error - managed method being called is null]
		this.<>DrawDebugData_LambdaJob0_entityQuery = constant58
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local35 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local35, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local36 = 0
		ulong local37 = 0
		System.Int32 constant64 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DrawDebugData_LambdaJob0", {'constant64' (constant value of type System.UInt16)}, local36, local37) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DrawDebugData_LambdaJob0_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ConnectedUser>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.InputCommandDataProxy>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDrawDebugData_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002B2E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00002B37$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


