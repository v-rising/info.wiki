Type: FreeCameraSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ulong local3 = 0

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._TimeScaleAccessor = constant7
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 1000) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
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

	Declaring Type: ProjectM.FreeCameraSystem
	System.Void OnUpdate()
		System.Int32 96 = 96
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    ProjectM.TimeScale singleton = .GetSingleton()
		endif
        
		System.Int32 32 = 32

		System.Single analogValue = .GetAnalogValue(32) //(AnalogInput inputType)
		System.Int32 64 = 64

		System.Single analogValue2 = .GetAnalogValue(64) //(AnalogInput inputType)

		System.Single analogValue3 = .GetAnalogValue()

		System.Single analogValue4 = .GetAnalogValue()
		System.Int64 local21 = 280

		[instruction error - managed method being called is null]

		if (float2 == 0)
            goto INSN_183909293
        endif

		INSN_183909293:
		System.Int64 local23 = 281

		[instruction error - managed method being called is null]

		if (float2 == 0)
            goto INSN_1839092AC
        endif

		INSN_1839092AC:

		System.Boolean isInputPressed = .IsInputPressed()
		System.Int64 local28 = 304

		[instruction error - managed method being called is null]
		System.Int64 local30 = 306

		[instruction error - managed method being called is null]

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Core.TimeData time = base.Time
		System.Single deltaTime = time.DeltaTime
		ulong local38 = 0

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble
		analogValue3 = analogValue4
		analogValue3 = analogValue
		analogValue3 = analogValue2

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FreeCameraJob_entityQuery = this.<>FreeCameraJob_entityQuery
		ulong local49 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_18390940A
        endif
		 += 8

		INSN_18390940A:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FreeCameraJob_profilerMarker = this.<>FreeCameraJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob>()
		System.Int64 local55 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant43 != 0)
            goto INSN_1839095A6
        endif

		if (local55 == 0)
            goto INSN_183909491
        endif
		System.UInt32 local57 = local55 - 1

		INSN_183909491:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 96 = 96

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant59 != 0)
            goto INSN_1839095B1
        endif
		ulong local67 = 0

		System.Double realtimeSinceStartupAsDouble2 = UnityEngine.Time.realtimeSinceStartupAsDouble
		return

		INSN_1839095A6:

		INSN_1839095B1:



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	ProjectM.FreeCameraSystem/FreeInputs UpdateInputs()
		System.Int32 32 = 32

		System.Single analogValue = il2cppMethodInfo.GetAnalogValue(32) //(AnalogInput inputType)
		System.Int32 64 = 64

		System.Single analogValue2 = il2cppMethodInfo.GetAnalogValue(64) //(AnalogInput inputType)

		System.Single analogValue3 = il2cppMethodInfo.GetAnalogValue()

		System.Single analogValue4 = il2cppMethodInfo.GetAnalogValue()
		System.Int64 local13 = 280

		[instruction error - managed method being called is null]

		if (float2 != 0)
		endif
        
		System.Int64 local16 = 281

		[instruction error - managed method being called is null]

		if (float2 == 0)
            goto INSN_183909B41
        endif

		INSN_183909B41:

		System.Boolean isInputPressed = il2cppMethodInfo.IsInputPressed()
		System.Int64 local21 = 304

		[instruction error - managed method being called is null]
		System.Int64 local23 = 306

		[instruction error - managed method being called is null]
		analogValue3 = analogValue4
		analogValue3 = analogValue
		analogValue3 = analogValue2
		this. = analogValue3
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.FreeCameraSystem.<>GetEntityQuery_ForFreeCameraJob_From()
		this.<>FreeCameraJob_entityQuery = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FreeCameraJob", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FreeCameraJob_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.FreeCameraSystem.<>GetEntityQuery_ForRayCastTarget_From()
		this.<>RayCastTarget_entityQuery = constant23
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local17 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local17, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant29 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RayCastTarget", {'constant29' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RayCastTarget_profilerMarker = intPtr2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFreeCameraJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FreeCameraState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioListener>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CameraTarget>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.FreeCamera>()
		local4[5] = componentType6
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant40
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRayCastTarget_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.FreeCameraState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CameraTarget>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.FreeCamera>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem
	static System.Void Initialize$<>c__DisplayClass_FreeCameraJob_RunWithoutJobSystem_0000001D$BurstDirectCall()
		return


