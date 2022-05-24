Type: GameplayInputSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 1000) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.InputState _InputState = this._InputState
		ProjectM.InputFlag inputsDown = this._InputState.InputsDown
		this._LastInputState = _InputState
		ProjectM.InputFlag inputsUpInThisContext = this._InputState.InputsUpInThisContext
		this._LastInputState.InputsDown = inputsDown
		ProjectM.InputFlag inputsPressedInThisContext = this._InputState.InputsPressedInThisContext
		this._LastInputState.InputsUpInThisContext = inputsUpInThisContext
		System.Single single = this._InputState.MouseWorldPosition.z
		this._LastInputState.InputsPressedInThisContext = inputsPressedInThisContext
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = this._InputState.MouseWorldPositionPlayerPlane
		this._LastInputState.MouseWorldPosition.z = single
		System.Single single2 = this._InputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		this._LastInputState.MouseWorldPositionPlayerPlane = mouseWorldPositionPlayerPlane
		  = this.
		this._LastInputState.MouseWorldPositionPlayerPlaneTerrainProjection.y = single2
		  = this.
		this. = mouseWorldPositionPlayerPlane
		ProjectM.InputFlag inputsDown2 = inputState.InputsDown
		this. = single2
		this._InputState = constant4
		ProjectM.InputFlag inputsUpInThisContext2 = inputState.InputsUpInThisContext
		this._InputState.InputsDown = inputsDown2
		ProjectM.InputFlag inputsPressedInThisContext2 = inputState.InputsPressedInThisContext
		this._InputState.InputsUpInThisContext = inputsUpInThisContext2
		System.Single single3 = inputState.MouseWorldPosition.z
		this._InputState.InputsPressedInThisContext = inputsPressedInThisContext2
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane2 = inputState.MouseWorldPositionPlayerPlane
		this._InputState.MouseWorldPosition.z = single3
		System.Single single4 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		this._InputState.MouseWorldPositionPlayerPlane = mouseWorldPositionPlayerPlane2
		  = inputState.
		this._InputState.MouseWorldPositionPlayerPlaneTerrainProjection.y = single4
		  = inputState.
		this. = mouseWorldPositionPlayerPlane2
		this. = single4

		System.Boolean boolean = base.HasSingleton<ProjectM.DisableSendAimInput>()

		if (boolean != False)
		    System.Single single5 = this._LastInputState.MouseWorldPosition.z
		    this._InputState.MouseWorldPosition.z = single5
		    System.Single single6 = this._LastInputState.MouseWorldPerspectivePositionPlane.z
		    this._InputState.MouseWorldPerspectivePositionPlane.z = single6
		    System.Single single7 = this._LastInputState.MouseWorldPositionPlayerPlaneTerrainProjection.z
		    this._InputState.MouseWorldPositionPlayerPlaneTerrainProjection.z = single7
		    System.Single single8 = this._LastInputState.MouseWorldPositionPlayerPlane.z
		    this._InputState.MouseWorldPositionPlayerPlane.z = single8
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem
	System.Void OnUpdate()

		System.Boolean boolean = base.HasSingleton<ProjectM.Replays.ClientReplayPlayerEnabled>()

		if (boolean == False)
		    ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		    Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		    System.Boolean _IsAutoMoving = this._IsAutoMoving
		    ulong local14 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = base.HasSingleton<ProjectM.Network.LocalCharacter>()

		    if (boolean2 != False)

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    endif
            
		    ProjectM.InputState _LastInputState = this._LastInputState
		    ProjectM.InputFlag inputsDown = this._LastInputState.InputsDown
		    ProjectM.InputFlag inputsUpInThisContext = this._LastInputState.InputsUpInThisContext
		    ProjectM.InputFlag inputsPressedInThisContext = this._LastInputState.InputsPressedInThisContext
		    System.Single single = this._LastInputState.MouseWorldPosition.z
		    Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = this._LastInputState.MouseWorldPositionPlayerPlane
		    System.Single single2 = this._LastInputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		      = this.
		      = this.
		    ProjectM.InputState _InputState = this._InputState
		    ProjectM.InputFlag inputsDown2 = this._InputState.InputsDown
		    ProjectM.InputFlag inputsUpInThisContext2 = this._InputState.InputsUpInThisContext
		    ProjectM.InputFlag inputsPressedInThisContext2 = this._InputState.InputsPressedInThisContext
		    System.Single single3 = this._InputState.MouseWorldPosition.z
		    Unity.Mathematics.float3 mouseWorldPositionPlayerPlane2 = this._InputState.MouseWorldPositionPlayerPlane
		    System.Single single4 = this._InputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		      = this.
		      = this.

		    System.Boolean boolean3 = base.HasSingleton<ProjectM.ResetMovementCameraDirection>()
		    System.Single single5 = this._LastValidAimDirection.z

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>UpdatePlayerInputs_entityQuery = this.<>UpdatePlayerInputs_entityQuery
		    ulong local41 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_18226E9CF
            endif
		     += 8

		    INSN_18226E9CF:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>UpdatePlayerInputs_profilerMarker = this.<>UpdatePlayerInputs_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant31 != 0)
                goto INSN_18226EA84
            endif

		    .WriteToDisplayClass()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18226EA84:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem
	static Unity.Mathematics.float3 GetProjectileAimPosition(ProjectM.InputState inputState, Unity.Physics.CollisionWorld& collisionWorld, Unity.Mathematics.float3 cameraPosition)
		  = collisionWorld.
		return inputState



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem
	System.Void .ctor()
		this._LastValidAimDirection.z = local3

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.GameplayInputSystem.<>GetEntityQuery_ForUpdatePlayerInputs_From()
		this.<>UpdatePlayerInputs_entityQuery = constant10
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant20 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdatePlayerInputs", {'constant20' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdatePlayerInputs_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local14[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalCharacter_25 = constant27
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdatePlayerInputs_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.KeyboardInput>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraUser>()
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

	Declaring Type: ProjectM.GameplayInputSystem
	static System.Void Initialize$<>c__DisplayClass_UpdatePlayerInputs_RunWithoutJobSystem_00001299$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


