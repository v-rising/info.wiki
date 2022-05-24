Type: SpawnMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)

		if (this._ExitCountDown == False)
		    keyFlags.value__ = constant2
		    analogFlags.value__ = constant6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputUp = inputState.IsInputUp(0x40000000) //(InputFlag flag)

		if (isInputUp != False)
		    System.Int32 9 = 9

		    ProjectM.UI.ViewManager.GoToView(9) //(ViewLocation view)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SpawnMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant22

		base.RequireForUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._LocalUserAccessor = constant27

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		this._ButtonKeyValue = constant31
		System.String format = localizedKeyValue.IntValue.Format
		this._ButtonKeyValue = format
		System.String format2 = localizedKeyValue.FloatValue.Format
		this._ButtonKeyValue = format2
		System.Type _ValueType = localizedKeyValue._ValueType
		this._ButtonKeyValue = _ValueType
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 506) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize(this) //(SpawnMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local8, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant15 == 0)
		    . = 3212836864
		    . = 0
		    . = 1073741824

		    System.Boolean boolean = .HasSingleton<ProjectM.QuickStartup>()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	System.Void OnUpdate()
		System.Int32 80 = 80
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    if (this._ExitCountDown != local4)

		        if (this._IsQuickStartup == local4)
		            System.Single _ExitTime = this._ExitTime

		            Unity.Core.TimeData time = base.Time
		            this._ExitTime = _ExitTime
		            ulong local10 = 0
		        endif
                

		        Unity.Entities.World world = base.World
		        ulong local14 = 0

		        ProjectM.UI.HUDMenuManager.GoToMenu(world, local14) //(World clientWorld, HUDMenuType menu)
		        this._ExitCountDown = local4
		    endif
            

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local21 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_180C43E05
            endif
		     += 8

		    INSN_180C43E05:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		    System.Int64 local27 = 1
		    System.Int64 local28 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant24 != 0)
                goto INSN_180C43FFF
            endif

		    if (local27 == 0)
                goto INSN_180C43EA5
            endif
		    System.UInt32 local30 = local27 - 1

		    INSN_180C43EA5:

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity singletonEntity = local5.GetSingletonEntity()

		    System.Boolean boolean2 = TutorialUtilities.HasCompletedTutorials()

		    if (boolean2 != False)
                goto INSN_180C43EFA
            endif

		    ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		    INSN_180C43EFA:
		    System.Boolean local37 = constant34 != 0

		    if (constant34 == 0)
                goto INSN_180C43F21
            endif

		    Unity.Core.TimeData time2 = .Time

		    INSN_180C43F21:

		    [instruction error - managed method being called is null]
		    ulong local41 = 0

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local41) //(IntPtr markerPtr)

		    if (constant42 != 0)
                goto INSN_180C4400A
            endif

		    [instruction error - managed method being called is null]
		endif
        
		return

		INSN_180C43FFF:

		INSN_180C4400A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.SpawnMenu>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant30
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local13, local14) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		System.Int64 local16 = 1
		Unity.Entities.EntityQueryDesc[] local17 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local17[0] = entityQueryDesc2
		System.Int64 local20 = 2
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnSleepingBuff>()
		local21[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local21[1] = componentType3
		entityQueryDesc2.All = local21

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant58
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local27 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local27, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local31 = 0
		ulong local32 = 0
		System.Int32 constant68 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant68' (constant value of type System.UInt16)}, local31, local32) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr2
		System.Int64 local34 = 1
		Unity.Entities.EntityQueryDesc[] local35 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local35[0] = entityQueryDesc3
		System.Int64 local38 = 1
		Unity.Entities.ComponentType[] local39 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.SpawnMenu>()
		local39[0] = componentType4
		entityQueryDesc3.All = local39

		[instruction error - managed method being called is null]
		ulong local42 = 0
		ulong local43 = 0
		System.Int32 constant88 = 1
		this.<>OnUpdate_LambdaJob1_entityQuery = constant87

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant88' (constant value of type System.UInt16)}, local42, local43) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.SpawnMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnSleepingBuff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.SpawnMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000B34$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


