Type: TopdownCameraSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Sequencer.ZoomModifierSystem existingSystem = world.GetExistingSystem<ProjectM.Sequencer.ZoomModifierSystem>()
		this._ZoomModifierSystem = existingSystem
		ulong local4 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.FreezeCameraMouseTracking>()
		local6[0] = componentType

		[instruction error - managed method being called is null]
		ulong local9 = 0
		this._FreezeMouseInputQuery = constant18

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._TimeScaleAccessor = constant21

		base.RequireSingletonForUpdate<ProjectM.HybridCameraData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 1000) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.InputFlag inputsDown = inputState.InputsDown
		this._InputState = constant1
		ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		this._InputState.InputsDown = inputsDown
		ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		this._InputState.InputsUpInThisContext = inputsUpInThisContext
		System.Single single = inputState.MouseWorldPosition.z
		this._InputState.InputsPressedInThisContext = inputsPressedInThisContext
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		this._InputState.MouseWorldPosition.z = single
		System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		this._InputState.MouseWorldPositionPlayerPlane = mouseWorldPositionPlayerPlane
		  = inputState.
		this._InputState.MouseWorldPositionPlayerPlaneTerrainProjection.y = single2
		  = inputState.
		this. = mouseWorldPositionPlayerPlane
		this. = single2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 360
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 272

		System.Boolean local9 = .HasSingleton()

		if (local9 != False)

		    ProjectM.TimeScale local10 = .GetSingleton()
		endif
        
		ulong local11 = 0

		System.Boolean local12 = .IsEmptyIgnoreFilter
		System.Boolean local13 = local12 == False
		ulong local14 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local15 = base.Entities
		ulong local16 = 0
		ulong local17 = 0

		.ScheduleTimeInitialize()
		ulong local18 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local19 = this.<>UpdateCameraInputs_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local20 = ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local21 = 0
		Unity.Profiling.ProfilerMarker local22 = this.<>UpdateCameraInputs_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs>(local16, local19, local20) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local24 = 1
		ulong local25 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local16) //(IntPtr markerPtr)

		if (constant32 != 0)
            goto INSN_183911006
        endif

		if (local24 == 0)
            goto INSN_183910D33
        endif
		System.UInt32 local26 = local24 - 1

		INSN_183910D33:
		ulong local27 = 0

		[instruction error - managed method being called is null]
		ulong local28 = 0

		Unity.Core.TimeData local29 = .Time
		System.Single local30 = local29.DeltaTime
		ulong local31 = 0

		System.Double local32 = UnityEngine.Time.realtimeSinceStartupAsDouble
		ulong local34 = 0

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> local35 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache local37 = local35.m_Cache



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	System.Void UpdateCameraInputs(ProjectM.TopdownCamera& cameraData, System.Boolean freezeMouseInputs, ProjectM.TopdownCameraState& cameraState)

		if (freezeMouseInputs == False)
		    ulong local5 = 0
		    System.Int32 16 = 16

		    System.Single analogValue = .GetAnalogValue(16) //(AnalogInput inputType)

		    System.Boolean isInputPressed = .IsInputPressed(0x200000000000) //(InputFlag flag)

		    if (isInputPressed != False)
		        System.Int32 32 = 32

		        System.Single analogValue2 = .GetAnalogValue(32) //(AnalogInput inputType)
		        System.Int32 64 = 64

		        System.Single analogValue3 = .GetAnalogValue(64) //(AnalogInput inputType)
		    endif
            
		    System.Single maxPitch = cameraState.ZoomSettings.MaxPitch
		    analogValue = maxPitch

		    [instruction error - managed method being called is null]

		    if (isInputPressed != False)
                goto INSN_18391156A
            endif

		    if (maxPitch <= 0x42B40000)
                goto INSN_18391156E
            endif

		    INSN_18391156A:

		    INSN_18391156E:

		    [instruction error - managed method being called is null]

		    if (isInputPressed != False)
                goto INSN_1839115E5
            endif

		    if (local5 > 0x42B40000)
                goto INSN_1839115E5
            endif

		    if (local5 == 0x42B40000)
                goto INSN_1839115E5
            endif
		    System.Single local23 =  * cameraState.PitchPercent

		    [instruction error - managed method being called is null]

		    if (isInputPressed != False)
                goto INSN_1839115C6
            endif

		    if (local23 <= 0x3F800000)
                goto INSN_1839115C9
            endif

		    INSN_1839115C6:

		    INSN_1839115C9:

		    [instruction error - managed method being called is null]

		    if (isInputPressed != False)
                goto INSN_1839115DD
            endif

		    if (local5 <= 0x3F800000)
                goto INSN_1839115E0
            endif

		    INSN_1839115DD:
		    ulong local25 = 0

		    INSN_1839115E0:
		    cameraState.PitchPercent = local25

		    INSN_1839115E5:
		    System.Single single = cameraState.Yaw
		    cameraState.Yaw = single

		    [instruction error - managed method being called is null]

		    if (isInputPressed == False)
                goto INSN_183911637
            endif

		    [instruction error - managed method being called is null]

		    if (isInputPressed != False)
                goto INSN_18391168A
            endif

		    INSN_183911637:
		    System.Single local29 = analogValue * cameraData.ZoomSpeed
		    cameraState.Target = local29
		    single = local29
		    ProjectM.ZoomSettings zoomSettings = cameraState.ZoomSettings
		    System.Single maxZoom = cameraState.ZoomSettings.MaxZoom

		    [instruction error - managed method being called is null]

		    if (isInputPressed != False)
                goto INSN_18391166A
            endif

		    if (local29 <= maxZoom)
                goto INSN_18391166D
            endif

		    INSN_18391166A:
		    local29 = maxZoom

		    INSN_18391166D:
		    single = local29

		    [instruction error - managed method being called is null]

		    if (isInputPressed != False)
                goto INSN_183911681
            endif

		    if (zoomSettings <= local29)
                goto INSN_183911685
            endif

		    INSN_183911681:

		    INSN_183911685:
		    cameraState.Target = zoomSettings

		    INSN_18391168A:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TopdownCameraState>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TopdownCamera>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>UpdateCameraInputs_entityQuery = constant38
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local15 = 0
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant44 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateCameraInputs", {'constant44' (constant value of type System.UInt16)}, local15, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateCameraInputs_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.TopdownCameraSystem.<>GetEntityQuery_ForTopdownCameraJob_From()
		this.<>TopdownCameraJob_entityQuery = constant46
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		System.Int32 constant56 = 1
		ulong local27 = 0
		ulong local28 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TopdownCameraJob", {'constant56' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TopdownCameraJob_profilerMarker = intPtr2
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local30 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local30[0] = componentType4

		[instruction error - managed method being called is null]
		System.Int32 1 = 1
		this._SingletonEntityQuery_HybridCameraData_1 = constant63
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.BuildMenuState>()
		local33[0] = componentType5

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_BuildMenuState_2 = constant71
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateCameraInputs_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCamera>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TopdownCameraState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TopdownCamera>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTopdownCameraJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TopdownCameraState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioListener>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraTarget>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TopdownCamera>()
		local4[5] = componentType6
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant40
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem
	static System.Void Initialize$<>c__DisplayClass_TopdownCameraJob_RunWithoutJobSystem_000000CD$BurstDirectCall()
		return


