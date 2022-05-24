Type: OrbitCameraSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 1000) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem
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

	Declaring Type: ProjectM.OrbitCameraSystem
	System.Void OnUpdate()
		ulong local4 = 0
		System.Int32 32 = 32

		System.Single analogValue = .GetAnalogValue(32) //(AnalogInput inputType)
		System.Int32 64 = 64

		System.Single analogValue2 = .GetAnalogValue(64) //(AnalogInput inputType)
		System.Int32 16 = 16

		System.Single analogValue3 = .GetAnalogValue(16) //(AnalogInput inputType)
		ulong local11 = 0
		System.Int64 local13 = 280

		[instruction error - managed method being called is null]

		if (float2 != 0)
		endif
        
		System.Int64 local15 = 281

		[instruction error - managed method being called is null]

		if (float2 == 0)
            goto INSN_18390E515
        endif

		INSN_18390E515:

		System.Boolean isInputPressed = .IsInputPressed()
		System.Int64 local20 = 304

		[instruction error - managed method being called is null]
		System.Int64 local22 = 306

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		System.Boolean keyInt = UnityEngine.Input.GetKeyInt(8) //(KeyCode key)

		Unity.Core.TimeData time = base.Time
		System.Single deltaTime = time.DeltaTime

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		analogValue = analogValue2
		analogValue = analogValue3

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OrbitCameraJob_entityQuery = this.<>OrbitCameraJob_entityQuery
		ulong local39 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_18390E635
        endif
		 += 8

		INSN_18390E635:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OrbitCameraJob_profilerMarker = this.<>OrbitCameraJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant33 != 0)
            goto INSN_18390E6B8
        endif
		return

		INSN_18390E6B8:



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem
	ProjectM.OrbitCameraSystem/OrbitInputs UpdateInputs()
		System.Int32 32 = 32

		System.Single analogValue = il2cppMethodInfo.GetAnalogValue(32) //(AnalogInput inputType)
		System.Int32 64 = 64

		System.Single analogValue2 = il2cppMethodInfo.GetAnalogValue(64) //(AnalogInput inputType)
		System.Int32 16 = 16

		System.Single analogValue3 = il2cppMethodInfo.GetAnalogValue(16) //(AnalogInput inputType)
		System.Int64 local8 = 280
		ulong local9 = 0

		[instruction error - managed method being called is null]

		if (float2 != 0)
		endif
        
		System.Int64 local11 = 281

		[instruction error - managed method being called is null]

		if (float2 == 0)
            goto INSN_18390E9F4
        endif

		INSN_18390E9F4:

		System.Boolean isInputPressed = il2cppMethodInfo.IsInputPressed()
		System.Int64 local16 = 304

		[instruction error - managed method being called is null]
		System.Int64 local18 = 306

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		System.Boolean keyInt = UnityEngine.Input.GetKeyInt(8) //(KeyCode key)
		analogValue = analogValue2
		analogValue = analogValue3
		this. = local9
		this.m_StatePtr = isInputPressed
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem
	System.Void OnCreateForCompiler()
		ulong local1 = 0

		base..ctor(local1) //(Int32 lcid)

		Unity.Entities.EntityQuery entityQuery = ProjectM.OrbitCameraSystem.<>GetEntityQuery_ForOrbitCameraJob_From()
		this.<>OrbitCameraJob_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OrbitCameraJob", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OrbitCameraJob_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOrbitCameraJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.OrbitCameraState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioListener>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraTarget>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.OrbitCamera>()
		local4[5] = componentType6
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant40
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem
	static System.Void Initialize$<>c__DisplayClass_OrbitCameraJob_RunWithoutJobSystem_000000A2$BurstDirectCall()
		return


