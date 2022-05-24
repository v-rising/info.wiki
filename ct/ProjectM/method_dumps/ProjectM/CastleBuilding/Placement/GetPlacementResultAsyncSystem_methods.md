Type: GetPlacementResultAsyncSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()
		this._ScriptMapper = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant14
		ProjectM.Terrain.TerrainManager _TerrainManager = systemData._TerrainManager
		this._PlacementSystemData = _TerrainManager
		ProjectM.CastleBuilding.ApplyPlacementHistorySystem _ApplyPlacementHistorySystem = systemData._ApplyPlacementHistorySystem
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PlacementOperationRequest' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local11[0] = componentType

		[instruction error - managed method being called is null]
		this._PlacementOperationRequests = constant26
		System.Collections.Generic.List`1<ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/Result> list = new System.Collections.Generic.List`1<ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/Result>()

		list..ctor(5) //(Int32 capacity)
		this._Results = list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem
	System.Void OnUpdate()
		ulong local17 = 0
		System.Collections.Generic.List`1<ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/Result> _Results = this._Results

		_Results.Clear()
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.Placement.PlacementOperationRequest> nativeArray = .ToComponentDataArray<ProjectM.CastleBuilding.Placement.PlacementOperationRequest>()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _PlacementOperationRequests = this._PlacementOperationRequests

		.DestroyEntity(_PlacementOperationRequests) //(EntityQuery entityQuery)

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData prepareJobData = .Prepare()
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		Unity.Collections.Allocator m_DeprecatedAllocator = prepareJobData._ApplyPlacementHistoryTileModelsToCreate.m_DeprecatedAllocator
		Unity.Collections.Allocator m_DeprecatedAllocator2 = prepareJobData._ApplyPlacementHistoryTileModelsToMove.m_DeprecatedAllocator

		ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData jobData = .CreateJobData()
		ulong local33 = 0

		if (local33 < )
		    System.Int32 0 = 0
		    ulong local43 = 0

		    if ( == local43)

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		        [instruction error - managed method being called is null]

		        base.CompleteDependency()
		        ulong local49 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>DoPlacementRequest_profilerMarker = this.<>DoPlacementRequest_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest>()
		        local17 += 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant52 != 0)
                    goto INSN_181F959BD
                endif

		        if (local17 == 0)
                    goto INSN_181F95524
                endif
		        System.Int32 -1 = 4294967295

		        INSN_181F95524:

		        [instruction error - managed method being called is null]
		    else

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		        [instruction error - managed method being called is null]

		        base.CompleteDependency()
		        Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequestNoBurstDueToLog.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>DoPlacementRequestNoBurstDueToLog_profilerMarker = this.<>DoPlacementRequestNoBurstDueToLog_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequestNoBurstDueToLog>()
		        local17 += 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant67 != 0)
                    goto INSN_181F959C8
                endif

		        if (local17 != 0)
		            System.Int32 -1 = 4294967295
		        endif
                

		        [instruction error - managed method being called is null]
		    endif
            

		    .Add()
		    local33 += 1
		endif
        
		ulong local70 = 0
		ulong local71 = 0
		System.Collections.Generic.List`1<ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/Result> _Results2 = this._Results
		ulong local73 = 0

		while (local71 < )
		    ulong local74 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _Results2._items
		    _items += local73
		    T local76 = _items[0]
		    T local77 = _items[2]
		    T local78 = _items[4]
		    T local79 = _items[6]
		    T local80 = _items[8]
		    T local81 = _items[10]
		    T local82 = _items[12]
		    T local83 = _items[14]
		    T local84 = _items[0]
		    T local85 = _items[2]
		    T local86 = _items[4]
		    T local87 = _items[6]
		    T local88 = _items[8]
		    ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		    _ScriptMapper.CallOnPlacementResultFunction()

		    .Dispose()
		    local70 += 1
		    local73 += 232
		    local71 = local70
		    System.Collections.Generic.List`1<ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/Result> _Results3 = this._Results
		endwhile
        
		return

		INSN_181F959BD:

		INSN_181F959C8:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local4 = 0

		jobRunWithoutJobSystemDelegate..ctor(local4, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequestNoBurstDueToLog.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 constant15 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DoPlacementRequestNoBurstDueToLog", {'constant15' (constant value of type System.UInt16)}, local5, local6) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DoPlacementRequestNoBurstDueToLog_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobRunWithoutJobSystemDelegate2..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate3
		ulong local14 = 0
		ulong local15 = 0
		System.Int32 constant25 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DoPlacementRequest", {'constant25' (constant value of type System.UInt16)}, local14, local15) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DoPlacementRequest_profilerMarker = intPtr2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem
	static System.Void Initialize$<>c__DisplayClass_DoPlacementRequest_RunWithoutJobSystem_00002751$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


